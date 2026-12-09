<div align="center">

<img src="https://raw.githubusercontent.com/claudiondev/claudiondev/main/assets/me.svg" width="608" alt="GET /me: Claudio Nascimento, Desenvolvedor Full Stack, Java e Spring Boot, aberto a estágio e vaga júnior" />

Campina Grande, PB · Aberto a estágio e vaga júnior (presencial, híbrido ou remoto)

<a href="https://www.linkedin.com/in/claudionascimento-dev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:claudiondev@gmail.com"><img src="https://img.shields.io/badge/E--mail-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="E-mail" /></a>

</div>

<br>

Construo sistemas completos: API REST segura em Java e Spring Boot, interface em React e deploy em produção. Atuo como freelancer, entregando software em uso real para consultórios e pequenos negócios, e curso Análise e Desenvolvimento de Sistemas na UNIASSELVI.

## Como eu trabalho

- **Arquitetura em camadas**, DTOs de entrada e saída e tratamento de erros centralizado
- **Segurança desde o início:** JWT, controle de acesso por perfil, rate limiting, refresh token rotativo e proteção contra IDOR
- **Banco versionado com Flyway**, sem `ddl-auto=update`
- **Testes automatizados:** JUnit 5, Mockito, MockMvc e PostgreSQL real nos testes de integração
- **CI com GitHub Actions**, Docker e deploy (Vercel, Render, Neon)

## Stack

<div align="center">
<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=java,spring,nestjs,react,ts,js,vite,tailwind,postgres,mysql,prisma,docker,githubactions,git,vercel&theme=light&perline=15&v=2" />
  <img src="https://skillicons.dev/icons?i=java,spring,nestjs,react,ts,js,vite,tailwind,postgres,mysql,prisma,docker,githubactions,git,vercel&theme=dark&perline=15&v=2" alt="Java, Spring Boot, NestJS, React, TypeScript, JavaScript, Vite, Tailwind CSS, PostgreSQL, MySQL, Prisma, Docker, GitHub Actions, Git, Vercel" />
</picture>
</div>

<br>

Também no dia a dia: Spring Security, Spring Data JPA, JUnit, Flyway, Swagger, Render e Neon.

## Projetos

### PedAí — cardápio digital para lanchonetes

![em produção](https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o-2ea043?style=flat-square) [pedaidigital.com.br](https://www.pedaidigital.com.br)

Cada lanchonete tem o seu link: o cliente monta o pedido pelo celular ou pelo QR da mesa, e ele chega no WhatsApp ou no painel do dono, sem comissão e sem app.

- Multi-tenant com `loja_id` filtrado pelo JWT
- Adicionais dos produtos em JSONB (PostgreSQL)
- O cliente faz o pedido sem criar conta

`Java` `Spring Boot` `React` `Vite` `Tailwind CSS` `PostgreSQL` `Cloudinary` · código privado, produto em uso

### Chaveiro Abençoado — gestão para chaveiros

![no ar](https://img.shields.io/badge/status-no%20ar-2ea043?style=flat-square) [Ver online](https://chaveiro-front.vercel.app/) · [API](https://github.com/claudiondev/chaveiro-back) · [Front-end](https://github.com/claudiondev/chaveiro-front)

PWA mobile-first com dois perfis (dono e funcionário): registro de serviços em poucos toques, caixa diário com fechamento e relatórios.

- JWT com sessão versionada (trocar a senha invalida os tokens antigos) e rate limiting no login
- Fiado, garantia e atendimento a domicílio com taxa de deslocamento
- Migrations com Flyway, documentação Swagger e testes de integração com PostgreSQL real

`Java` `Spring Boot` `Spring Security` `PostgreSQL` `Flyway` `Docker` `React` `Vite` `Tailwind CSS`

### LifeXP — planejador semanal gamificado

![no ar](https://img.shields.io/badge/status-no%20ar-2ea043?style=flat-square) [Ver online](https://lifexp-zeta.vercel.app/) · [Repositório](https://github.com/claudiondev/lifexp)

Organiza a semana em blocos ligados às áreas da vida, com XP e níveis, sem punição e sem ranking. Feito para aprender TypeScript vindo de Java/Spring, com as decisões comparadas ao Spring em documentação própria.

- JWT de curta duração com refresh token rotativo em cookie httpOnly; reuso de token revogado derruba a família de sessões
- Senhas com argon2id e livro-caixa de XP imutável, protegido por trigger no banco
- Monorepo pnpm com testes Vitest e e2e, e CI no GitHub Actions

`TypeScript` `NestJS` `Prisma` `PostgreSQL` `React` `Vite` `Tailwind CSS` `Docker`

### Zelo — prontuário digital offline para consultórios

![comercial](https://img.shields.io/badge/software-comercial-1f6feb?style=flat-square) [Versão pública com dados fictícios](https://github.com/claudiondev/Zelo-Consultas)

Usado por clínicas. Roda inteiro no computador do consultório, sem internet, distribuído como instalador Windows (`.msi`).

- Cadastro em formulário único e detecção de duplicidade por nome ou CPF
- Atestado e registro da consulta em PDF no modelo da clínica
- Backup automático a cada consulta, com cópia extra para pendrive

`Java` `Spring Boot` `Thymeleaf` `H2` `Maven`

<details>
<summary><b>Outros projetos</b></summary>

<br>

**RaphaBarber — agendamento para barbearia** · [Ver online](https://raphabarbercg-front.vercel.app/) · [API](https://github.com/claudiondev/raphabarber) · [Front-end](https://github.com/claudiondev/raphabarber-front)
API com JWT e controle de acesso por perfil, agenda sem conflitos de horário, portfólio de cortes e Swagger. Front-end em React com Tailwind CSS e Framer Motion.
`Java` `Spring Boot` `PostgreSQL` `React` `Tailwind CSS`

**Meu Controle Financeiro — finanças pessoais** · [Ver online](https://meu-financeiro-pessoal.vercel.app/) · [API](https://github.com/claudiondev/financeiro) · [Front-end](https://github.com/claudiondev/financeiro-front)
Gastos, salários, orçamentos, contas recorrentes, metas de economia e importação de extrato OFX, com mais de 150 testes automatizados e modo demo sem cadastro.
`Java` `Spring Boot` `MySQL` `Flyway` `React`

</details>

## Contato

Aberto a oportunidades de **estágio e vaga júnior como desenvolvedor Full Stack**, com foco em Java e Spring Boot.

<div align="center">

<a href="https://www.linkedin.com/in/claudionascimento-dev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:claudiondev@gmail.com"><img src="https://img.shields.io/badge/E--mail-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="E-mail" /></a>

</div>
