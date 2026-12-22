# Yan de Oliveira Ferreira

**Engenheiro de Software Full-Stack · Sistemas Críticos, SQL & IA Aplicada**  
Portfólio & Console de Arquitetura: **[yanoliveira.com.br](https://yanoliveira.com.br)** · **[yanoliveira.com.br/arquitetura](https://yanoliveira.com.br/arquitetura)** · Currículo 1p (PDF): **[yanoliveira.com.br/cv.pdf](https://yanoliveira.com.br/cv.pdf)**

Desenvolvo e sustento aplicações web, motores transacionais e integrações determinísticas de IA em **TypeScript (Node.js, React, Next.js)**, **Python** e **PostgreSQL**, hoje em operação diária para **mais de 85.000 pessoas** em ambientes Linux, Docker, AWS e Google Cloud.

---

### Repositório de Referência & Engenharia de Software

- **[Yantestes12/distributed-patterns-ts](https://github.com/Yantestes12/distributed-patterns-ts)** [![CI](https://github.com/Yantestes12/distributed-patterns-ts/actions/workflows/ci.yml/badge.svg)](https://github.com/Yantestes12/distributed-patterns-ts/actions/workflows/ci.yml)  
  Arquitetura Hexagonal (*Ports & Adapters*) em TypeScript estrito com motor SQLite B-Tree nativo, 98% de cobertura de testes (`Vitest` + `Supertest`) e validação E2E em navegador real (`Playwright`):
  - **Idempotência + Transactional Outbox + Dead Letter Queue:** gravação atômica de eventos de pagamento, trava `SHA-256` contra adulteração de payload (`409 Conflict`), *exponential backoff* e replay de DLQ.
  - **Lookup SQL Determinístico + Evals Anti-Alucinação:** resolução por índice B-Tree composto validado via `EXPLAIN QUERY PLAN` e suíte automatizada barrando SKUs fabricados ou desvio de preço.
  - **Benchmark Keyset (`WHERE id > ?`) vs. `OFFSET` + Tracing:** comparação reproduzível de paginação profunda e propagação de spans `X-Trace-Id`.

### Architecture Decision Records (ADRs)

1. **[ADR 0001: Lookup SQL Determinístico vs. RAG Vetorial Puro (+100.000 SKUs)](https://github.com/Yantestes12/distributed-patterns-ts/blob/main/docs/adr/0001-lookup-sql-deterministico-em-catalogo-100k-skus.md)**
2. **[ADR 0002: Lock SHA-256 + Transactional Outbox + Dead Letter Queue em Webhooks](https://github.com/Yantestes12/distributed-patterns-ts/blob/main/docs/adr/0002-idempotencia-transactional-outbox-e-dlq-em-webhooks.md)**
3. **[ADR 0003: Paginação Keyset e Sincronia por Watermark SQL em Listagens Grandes](https://github.com/Yantestes12/distributed-patterns-ts/blob/main/docs/adr/0003-paginacao-keyset-e-sincronia-por-watermark-sql.md)**

---

### Sistemas em Produção (Métricas Auditáveis)

| Sistema | Escopo Técnico | Escala Real |
| :--- | :--- | :--- |
| **Plataforma Integra & 4 Portais Federais** | React, TypeScript, Node.js, PostgreSQL, RabbitMQ, RBAC multi-setor, triggers SQL de reserva, geração de 78 modelos DOCX/PDF/XLSX e sincronia entre abas via watermarks SQL. | **62 rotas**, **88 núcleos**, **+38.000 cadastros** |
| **Assistente Técnico Tintas MC (WhatsApp Oficial)** | Qualificação de superfície/acabamento e consulta determinística em PostgreSQL para eliminar alucinação de código SKU, rendimento e preço. | **+100.000 SKUs** indexados |
| **Plataforma Transacional Desafio 16 Dias** | Concepção solo ponta a ponta: webhooks idempotentes de pagamento, fila assíncrona de liberação de acesso e banco relacional sob picos simultâneos. | **+16.000 usuárias** ativas |
| **Infraestrutura & Automação Distribuída** | Containers Docker, Traefik SSL, Linux Debian, AWS EC2, GCP, observabilidade ativa e orquestração em `n8n` Queue Mode + Redis. | **+240 workflows** ativos |

---

### Stack Principal & Certificações

- **Backend & Arquitetura:** TypeScript, Node.js, Python, APIs REST, Arquitetura Hexagonal, Webhooks Idempotentes, Transactional Outbox, RabbitMQ, Redis.
- **Banco de Dados:** PostgreSQL, SQLite, Modelagem Relacional, Índices Compostos, `EXPLAIN`, Paginação Keyset, Migrations e Constraints.
- **Frontend:** React, Next.js (SSR/CSR), TypeScript, HTML5, CSS3, Acessibilidade e Design Systems.
- **Qualidade & DevOps:** `Vitest`, `Supertest`, `Playwright`, CTFL / ISTQB, GitHub Actions CI/CD, Docker, Linux, AWS Cloud Practitioner, Microsoft Azure Fundamentals (AZ-900).

### Contato Direto (Assíncrono)

- **Portfólio:** [yanoliveira.com.br](https://yanoliveira.com.br)
- **LinkedIn:** [linkedin.com/in/yan-dev](https://www.linkedin.com/in/yan-dev/)
- **E-mail:** [yanargentina21@gmail.com](mailto:yanargentina21@gmail.com)
- **WhatsApp:** [+55 (22) 99798-4140](https://wa.me/5522997984140)
