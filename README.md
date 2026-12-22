# Yan de Oliveira Ferreira

Desenvolvedor Full-Stack (TypeScript, Node.js, React, Python e PostgreSQL).  
[yanoliveira.com.br](https://yanoliveira.com.br) · [yanoliveira.com.br/arquitetura](https://yanoliveira.com.br/arquitetura) · [Currículo (PDF)](https://yanoliveira.com.br/cv.pdf) · [LinkedIn](https://www.linkedin.com/in/yan-dev/) · [yanargentina21@gmail.com](mailto:yanargentina21@gmail.com)

Construo e mantenho em produção aplicações web, integrações de pagamento e automações em Linux/Docker (AWS e GCP) que hoje somam mais de 85 mil usuários cadastrados.

### Em produção

| Projeto | O que roda | Volume |
| :--- | :--- | :--- |
| **Plataforma Integra e 4 portais federais** | React, TypeScript, Node.js, PostgreSQL e RabbitMQ. Permissões por setor (RBAC), triggers SQL de reserva, emissão de 78 modelos DOCX/PDF/XLSX e sincronia incremental entre abas. | 62 rotas, 88 núcleos, +38 mil cadastros |
| **Assistente técnico Tintas MC (WhatsApp API Oficial)** | Extração de parâmetros técnicos via LLM com busca parametrizada em PostgreSQL e checagem pós-resposta para impedir erro de SKU, superfície ou preço. | +100 mil SKUs |
| **Desafio 16 Dias** | Checkout e área de membros próprios: recepção idempotente de webhooks Pix/cartão, fila assíncrona de liberação de acesso e PostgreSQL. | +16 mil usuárias |
| **Infraestrutura e automação** | Docker, Traefik, Debian, AWS EC2, GCP e clusters `n8n` em Queue Mode com Redis. | +240 workflows |

### Código aberto e notas de arquitetura

**[Yantestes12/distributed-patterns-ts](https://github.com/Yantestes12/distributed-patterns-ts)** [![CI](https://github.com/Yantestes12/distributed-patterns-ts/actions/workflows/ci.yml/badge.svg)](https://github.com/Yantestes12/distributed-patterns-ts/actions/workflows/ci.yml)  
Serviço HTTP em TypeScript estrito (`node:sqlite`, sem ORM, Vitest + Supertest + Playwright) isolando três partes que precisei resolver nos projetos acima, junto com os ADRs correspondentes:

- Webhooks de pagamento com lock `SHA-256`, Transactional Outbox e Dead Letter Queue ([ADR 0002](https://github.com/Yantestes12/distributed-patterns-ts/blob/main/docs/adr/0002-idempotencia-transactional-outbox-e-dlq-em-webhooks.md))
- Consulta de catálogo por índice composto no SQL e validação de SKU/preço na saída do modelo ([ADR 0001](https://github.com/Yantestes12/distributed-patterns-ts/blob/main/docs/adr/0001-lookup-sql-deterministico-em-catalogo-100k-skus.md))
- Paginação por cursor (`WHERE id > ?`) comparada com `OFFSET` alto e propagação de `X-Trace-Id` ([ADR 0003](https://github.com/Yantestes12/distributed-patterns-ts/blob/main/docs/adr/0003-paginacao-keyset-e-sincronia-por-watermark-sql.md))

### Stack e certificações

TypeScript, Node.js, React, Next.js, Python, PostgreSQL, SQLite, Redis, RabbitMQ, Docker, Linux, GitHub Actions, Vitest, Playwright.  
Certificações: CTFL (ISTQB), AWS Cloud Practitioner, Azure Fundamentals (AZ-900).
