# Итоговая практика по 9 модулю

## Данные для входа
- Имя пользователя: `ubuntu`
- Имя ресурса: `r-1node-k8s-module-9-2-6092927`
- IP-адрес: `158.160.17.92`

## Проброс портов

Prometheus
```bash
kubectl port forward -n monitoring services/mon-kube-prometheus-stack-prometheus 9090:9090
```

Grafana
```bash
kubectl port forward -n monitoring services/mon-grafana 3000:80
```
Пароль от Grafana: r4e3w2q1

Alertmanager
```bash
kubectl port forward -n monitoring services/mon-kube-prometheus-stack-alertmanager 9093:9093
```

MkDocs
```bash
kubectl port forward -n docs service/mkdocs 8080:80
```

## Сценарий срабатывания алерта
1. Пробрасываем порт для PodInfo
```bash
kubectl port forward -n demo deploy/podinfo 8082:9898
```
2. Запускаем скрипт
```bash
while true; do                                    
  for c in 1 2 3 2 1; do
    curl -s -o /dev/null "http://localhost:8082/delay/$c"
    sleep 0.2
  done
done
```
Состояние ошибок и latency PodInfo можно отследить по dashboard в Grafana: `http://localhost:3000/d/adjsnbc/podinfo?orgId=1&from=now-15m&to=now&timezone=browser&refresh=30s`

3. Должен сработать алерт `PodInfoLatencyIncreased` и через 5 мин пользователю `dev` должно прийти уведомление в Telegram

4. В **Grafana/OnCall/Alert groups** должен появиться алерт `PodInfoLatencyIncreased`, в нем ссылка на Runbook `http://localhost:8080/runbooks/http_5xx_rate_high/`
