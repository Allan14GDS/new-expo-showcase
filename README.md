# New Expo — Plataforma Institucional Multilíngue (LATAM)

![TanStack Start](https://img.shields.io/badge/TanStack_Start-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?style=for-the-badge&logo=resend&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

> **Projeto em produção:** [nxp-website.vercel.app](https://nxp-website.vercel.app)  
> **Desenvolvido na:** Mocelin Create  
> **Atuação:** Desenvolvedor Full Stack & Infraestrutura

![Capa New Expo](./assets/cover.jpg)

---

## Sobre o Projeto

A **New Expo** é um operador logístico especializado em feiras, eventos internacionais, projetos estratégicos (Governo, Segurança e Defesa) e operações na América Latina. O projeto consistiu no desenvolvimento de uma plataforma institucional multilíngue (**PT / EN / ES**) projetada para posicionamento global, geração de cotações localizadas e indexação técnica de ponta a ponta.

---

## Minha Atuação & Decisões Técnicas

- **Internacionalização (i18n) Própria & Tipada:** Arquitetura sem biblioteca externa, baseada em um mapa central tipado em TypeScript que conecta 9 páginas em 3 idiomas (**27 URLs indexáveis** com slugs traduzidos como `/pt/servicos`, `/en/services` e `/es/servicios`). A troca de idioma redireciona para a página equivalente preservando âncoras e alterna assets localizados (como variações do logo para PT e EN/ES).
- **SEO Multilíngue de Ponta a Ponta:** Geração centralizada de metadados por página e idioma, `canonical`, `hreflang` com `x-default`, Open Graph, Twitter Cards, dados estruturados **JSON-LD** (`Organization`, `WebSite`, `BreadcrumbList`), sitemap multilíngue e `robots.txt`.
- **Arquitetura Híbrida (SSG + Serverless):** Construída em **TanStack Start** (React 19 + Vite 7 + Nitro) na **Vercel**, com plugin próprio de build para pré-renderização estática das páginas, sitemap e 404. A função serverless fica reservada exclusivamente à API de cotação, com fallback automático para SSR.
- **Cotação & E-mail Transacional Localizado:** Integração com **Resend** para disparo de e-mails HTML com identidade visual e idioma do visitante. Formulário protegido com validação compartilhada em **Zod** (cliente e servidor) e camada antispam sem CAPTCHA (*honeypot* e tempo mínimo de preenchimento).
- **UI, Privacidade & Acessibilidade:** Interface construída com **Tailwind CSS 4**, **shadcn/ui (Radix UI)** e **Framer Motion**, incluindo banner de consentimento de cookies versionado nos 3 idiomas, link *"pular para o conteúdo"* e suporte à preferência de movimento reduzido (`prefers-reduced-motion`).

---

## Galeria

### Serviços — Feiras & Eventos
![Feiras e Eventos](./assets/feiras-eventos.jpg)

### Projetos Internacionais & Cobertura Operacional
![Cobertura Operacional](./assets/cobertura-internacional.jpg)

### Governo, Segurança e Defesa
![Governo, Segurança e Defesa](./assets/governo-defesa.jpg)

### Sustentabilidade & Certificação ISO 14001
![Sustentabilidade](./assets/sustentabilidade.jpg)

---

## Propriedade Intelectual

Este repositório tem caráter exclusivamente documental e de portfólio (*Showcase / Case Study*). O código-fonte, identidade visual e ativos da **New Expo** são privados e de propriedade intelectual da **Mocelin Create / New Expo**.
