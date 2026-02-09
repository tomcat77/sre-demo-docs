# Runbook: PodInfo — On‑Call Incident Response

**Сервис:** PodInfo  
**Среда:** Kubernetes  
**Аудитория:** On‑call инженер (L1/L2)  
**Цель:** Быстро стабилизировать сервис и минимизировать impact

---

## 1. Когда использовать этот runbook

Используй этот runbook, если:

* PodInfo возвращает 5xx / таймауты
* растёт p95/p99 latency
* сработал alert от Ingress / Service / PodInfo
* пользователи жалуются на недоступность сервиса

---

## 2. Первичная оценка (1–2 минуты)

* ⏱ Время начала инцидента: `_____`
* 🌍 Namespace: `_____`
* 📈 Что алертит:

  * [ ] Error rate
  * [ ] Latency
  * [ ] Pod restarts
  * [ ] Другое: `_____`

Если impact высокий — **сразу переходи к разделу 4**.

---

## 3. Быстрые проверки состояния (до 10 минут)

### 3.1 Pods PodInfo

```bash
kubectl get pods -n <namespace> -l app=podinfo
```

Проверь:

* статусы `CrashLoopBackOff`, `Error`, `Pending`
* большое число `RESTARTS`

---

### 3.2 Deployment PodInfo

```bash
kubectl get deploy podinfo -n <namespace>
kubectl describe deploy podinfo -n <namespace>
```

Обратить внимание на:

* текущее количество реплик
* идущий rollout
* последние Events

---

### 3.3 Логи приложения

Последние логи:

```bash
kubectl logs deploy/podinfo -n <namespace> --tail=100
```

Если были рестарты:

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

Ищи:

* panic / fatal errors
* ошибки подключения (DB, API)
* OOM / timeout

---

### 3.4 Проверка недавних изменений

```bash
kubectl rollout history deploy/podinfo -n <namespace>
```

Если новый rollout совпадает по времени с инцидентом — **учитывай это при выборе шага восстановления**.

---

## 4. Быстрое восстановление (выбери один шаг)

### Вариант A — Перезапуск Deployment (default)

Используй, если:

* нет явной ошибки в конфигурации
* проблема могла быть временной (утечки, соединения)

```bash
kubectl rollout restart deploy/podinfo -n <namespace>
```

Проверь:

```bash
kubectl rollout status deploy/podinfo -n <namespace>
```

---

### Вариант B — Откат последнего деплоя

Используй, если:

* проблема началась сразу после релиза
* PodInfo раньше работал стабильно

```bash
kubectl rollout undo deploy/podinfo -n <namespace>
```

---

## 5. Проверка после восстановления

Убедись, что:

* pods PodInfo в статусе `Running`
* error rate снижается
* latency возвращается к норме
* нет новых рестартов

Зафиксируй:

* 🕒 Время восстановления: `_____`
* ✅ Что помогло: Restart / Rollback

---

## 6. Если сервис не восстановился

* проверить зависимости (DB, cache, external API)
* проверить лимиты CPU / memory PodInfo
* эскалировать владельцу сервиса

**Контакты владельцев:**

* Team: `_____`
* Slack / Pager: `_____`

---

## 7. Post‑Incident (после дежурства)

* описать причину (если известна)
* приложить логи / метрики
* создать тикет на follow‑up