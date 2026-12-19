# ParikshaHub - Events and Queues

## 1. Broker Setup

- **Broker:** RabbitMQ
- **Exchanges:**
- **Common Envelope Fields:** `eventId`, `eventType`, `version`, `timestamp`, `correlationId`, `payload`

## 2. Events

| Event Name | Version | Producer | Consumers | Description |
|------------|---------|----------|-----------|-------------|
| | v1 | | | |

### Example Event Shape

```json
{
  "eventId": "",
  "eventType": "",
  "version": 1,
  "timestamp": "",
  "correlationId": "",
  "payload": {}
}
```

## 3. Queues and Retry Rules

| Queue Name | Worker | Priority Support | Retry / Backoff | Dead-Letter Queue (DLQ) |
|------------|--------|------------------|-----------------|-------------------------|
| | | | | |

## 4. Department Notification Verification

- **Signature Method:**
- **Headers Included:**
- **Verification Steps for Departments:**
  1. 
  2. 
  3. 
