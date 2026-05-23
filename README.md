# ⏰ Distributed Job Scheduler

Agendador de tarefas com histórico de execuções, controle de status e execução manual.

## 🛠 Tecnologias
- Java 21 + Spring Boot 3.2
- Spring Scheduling (@Scheduled)
- PostgreSQL (jobs + histórico)
- Lombok

## 📋 Funcionalidades
- Criação de jobs com expressão cron
- Execução automática a cada 30 segundos
- Execução manual via API
- Histórico completo de execuções (SUCCESS/FAILED)
- Pausar e reativar jobs

## 🚀 Como rodar

```bash
docker-compose up -d
./mvnw spring-boot:run
```

## 📡 Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/jobs` | Lista todos os jobs |
| POST | `/api/jobs` | Cria um novo job |
| POST | `/api/jobs/{id}/run` | Executa manualmente |
| GET | `/api/jobs/{id}/history` | Histórico de execuções |
| PATCH | `/api/jobs/{id}/pause` | Pausa o job |

---
> Projeto desenvolvido por **Jhonata Breno** — Estudante de ADS | Backend Developer
