# João Victor Matias

Desenvolvedor Front-end com foco em React e TypeScript. Atuo no desenvolvimento e manutenção de sistemas web, com componentização e integração com APIs REST.

Em projetos próprios, também trabalho no back-end com NestJS, PostgreSQL e Prisma, do modelo de dados e regras de negócio até o deploy.

## Tecnologias principais

**Front-end:** React · TypeScript · JavaScript · HTML · CSS · Tailwind CSS · Next.js · React Router · SWR · Jotai · Formik · Yup · Axios

**Back-end:** Node.js · NestJS · PostgreSQL · Prisma · Redis · JWT · Argon2

**Testes:** Vitest · Testing Library · MSW · Playwright · Jest

**Infra e deploy:** Docker · GitHub Actions · Vercel · Cloudinary

## Projetos em destaque

### Zaimu — controle financeiro pessoal

[Demo](https://zaimufinanceiro.vercel.app) · [Front-end](https://github.com/jvctrsz/financial-frontend) · [API](https://github.com/jvctrsz/financial_api)

Aplicação full-stack de finanças pessoais em que os gastos são organizados por períodos que começam na data real de recebimento do salário, e não por mês-calendário. Compras no cartão separam o período cujo saldo foi comprometido do mês da fatura.

**API (NestJS)**

- Multiusuário, com isolamento de dados por usuário (`userId` obtido apenas do JWT)
- Access token e refresh token em cookie `httpOnly`, persistido, rotativo e revogável
- Rate limiting com Redis por usuário/IP e bloqueio de login após tentativas falhas
- Parcelamentos no cartão ou boleto, gastos fixos recorrentes, entradas, reservas e relatórios de saldo e fatura
- Regras de negócio documentadas em [RULES.md](https://github.com/jvctrsz/financial_api/blob/main/RULES.md)
- Testes com Jest; deploy serverless na Vercel ou em container com Docker Compose

**Front-end (React)**

- SPA responsiva, com estados de carregamento, vazio e erro em todas as telas
- Access token apenas em memória; sessão renovada automaticamente e sincronizada entre abas
- Testes de integração (Vitest + MSW) e E2E com verificações de acessibilidade (Playwright), rodando no CI
- Headers de segurança (CSP) configurados no deploy

**Tecnologias:** NestJS · React · TypeScript · PostgreSQL · Prisma · Redis · Vitest · Playwright · Jest · Docker · Vercel

---

### Julia Pedrozo Tattoo

[Site](https://juliapedrozotattoo.com.br) · [Repositório](https://github.com/jvctrsz/Julia-Pedrozo-Tattoo)

Site para uma tatuadora, com foco no portfólio de trabalhos. Projeto real, publicado em domínio próprio, com interface responsiva que representa a identidade visual da artista.

- Portfólio de trabalhos
- Área administrativa com gerenciamento de imagens
- Deploy em produção

**Tecnologias:** Next.js · React · TypeScript · Tailwind CSS · Prisma · Cloudinary · Vercel

## Contato

- [LinkedIn](https://www.linkedin.com/in/jvctrsz)
- [E-mail](mailto:jvictor26dev@gmail.com)
