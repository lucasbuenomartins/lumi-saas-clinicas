# Lumi: gestão para clínicas de estética

SaaS modular para clínicas de estética. A clínica começa pelo núcleo (clientes, equipe, unidades e permissões) e contrata só os módulos de que precisa.

> **Situação:** Etapa 1 de 6 entregue. Agenda, prontuário, financeiro, estoque, relacionamento e relatórios ainda não foram construídos e aparecem como "Em breve" no sistema.

**Projeto próprio de [Lucas Martins](https://github.com/lucasbuenomartins), Product Owner.** Conduzo o produto e uso IA generativa (Claude) para documentar e programar.

## O que já funciona

- **Clientes:** cadastro com aviso de duplicidade, busca sem acento, etiquetas, aniversariantes, consentimentos e exportação
- **Equipe e permissões:** acesso por função e por unidade, com dados de saúde fora das funções comerciais
- **Contratação por módulo:** planos, limites e regras do que acontece quando um módulo é desativado
- **Painel do SaaS:** empresas, planos, módulos e novidades
- **Adoção:** tour guiado em cada tela e aviso de novidades após o login
- **Acesso:** funciona no computador, no tablet e no celular, com tema claro e escuro

## Documentação de produto

| Documento | O que tem |
|---|---|
| [Visão e premissas](docs/01-visao-e-premissas.md) | Para quem é, princípios, premissas e perguntas em aberto |
| [Regras de negócio](docs/07-regras-de-negocio.md) | Agenda, pacotes, financeiro, estoque, prontuário e CRM |
| [Etapas e critérios de aceite](docs/09-etapas-e-criterios.md) | Roadmap, escopo da Etapa 1 e como cada critério foi verificado |
| [Perfis e permissões](docs/03-perfis-e-permissoes.md) | O que cada função vê e faz |

A lista completa está em [docs](docs/README.md).

## Por que começar pelo cadastro de clientes

O cliente é a identidade única usada por todos os outros módulos. Começar por ele permitiu validar cedo o isolamento entre empresas, as permissões e o tour. Serviços e profissionais ficaram para a Etapa 2, porque suas regras nascem junto com a agenda.

## Como rodar

Você precisa de [Node.js 22+](https://nodejs.org), pnpm e [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/lucasbuenomartins/lumi-saas-clinicas.git
cd lumi-saas-clinicas
pnpm install
cp .env.example .env
docker compose up -d
pnpm db:migrate
pnpm db:seed
pnpm dev
```

Abra http://localhost:5173. Os dados são fictícios e a senha de demonstração é `Senha@123`.

| Perfil | E-mail | O que ver |
|---|---|---|
| Responsável | ana@bellapele.com.br | Tudo, inclusive plano e funções |
| Secretária | carla@bellapele.com.br | Clientes e cadastro rápido |
| Profissional | julia@bellapele.com.br | Escolha de clínica e consulta |
| Comercial | paula@bellapele.com.br | CPF mascarado, sem dados de saúde |
| Suporte da plataforma | admin@plataforma.local | Painel do SaaS, em `/admin` |

## Tecnologia

TypeScript, React, Fastify, PostgreSQL, Drizzle, Tailwind, Vitest e Playwright. Os dados de cada empresa são isolados no próprio banco (Row Level Security). Detalhes em [arquitetura](docs/05-arquitetura.md).

```bash
pnpm typecheck
pnpm test
pnpm e2e
```
