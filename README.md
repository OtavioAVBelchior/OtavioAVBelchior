<div align="center">

# Otávio Belchior

### Coordenador de TI | Tech Lead | Segurança da Informação (AppSec) | Sistemas corporativos em produção

*Construo sistemas que rodam em produção e protejo o que construo.*

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/otavioavbelchior/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:otavioavbelchior@gmail.com)
![Localização](https://img.shields.io/badge/São_João_del--Rei,_MG-333333?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

---

## O que eu faço

Coordeno a TI de uma indústria e respondo direto à diretoria. Minha rotina mistura três frentes que normalmente ficam em pessoas diferentes: **liderar a equipe e o roadmap**, **construir os sistemas** e **proteger o que está em produção**.

Tecnólogo em **Cibersegurança**, cursando **Ciência da Computação**. Foco em segurança defensiva e AppSec aplicado a sistema real, não a laboratório.

## Resultados na Akafloor

<div align="center">

| **69% do ERP próprio** | **122,4 h/mês** | **133 ataques** | **3,1 mil commits** |
|:---:|:---:|:---:|:---:|
| 25 de 36 submódulos ativos em nov/2026 | devolvidas à operação por automação | bloqueados em 16 dias de monitoramento | da organização em ~90 dias sob minha coordenação |

</div>

- **ERP próprio substituindo o TOTVS Protheus**, em produção, com 7 de 10 módulos ativos e cobertura acompanhada mensalmente com a diretoria
- **Central de atendimento WhatsApp** construída do zero, substituindo ferramenta terceira e operando o comercial da empresa
- **CRM próprio** substituindo o RD Station, com economia estimada acima de R$ 2.700/mês
- **Sistema de propostas, e-mail corporativo próprio e dashboards** de TI e comercial, todos em produção
- **Site e loja virtual**: visitas 33% acima desde maio/2026, com página de Outlet 39% mais rápida no mobile
- **Segurança**: MFA em implantação em todo o ecossistema, monitoramento de 5 sistemas críticos, auditoria de código e LGPD no dia a dia
- **Gestão**: apresentação executiva mensal com entregas, cobertura do ERP, riscos e pedido de decisão

## Sistemas em produção

> Código corporativo privado. Aqui está o problema, a arquitetura e as decisões.

### ERP corporativo proprietário

Substitui processos do TOTVS Protheus em uma indústria. Logística e Manutenção concluídos, Compras implantado, Comercial, PCP, Produção e Controladoria em andamento.

- Fluxos de aprovação ponta a ponta: solicitação, pedido e financeiro
- Autenticação centralizada com Keycloak (OIDC), papéis e grupos por área
- Auditoria de alterações, logs centralizados e mapa de cobertura por módulo

`Java` `Spring Boot` `React` `TypeScript` `PostgreSQL` `Keycloak`

### Central de conversas WhatsApp

Atendimento comercial via API oficial do WhatsApp, integrado ao CRM. Desenvolvida e mantida por mim, do backend à tela de atendimento.

- Templates oficiais Meta, webhooks em tempo real e régua de cadência
- Login por convite, sessão httpOnly, papéis de acesso e auditoria de segurança de código
- Retenção de conversas e mídia com política LGPD

`Node.js` `TypeScript` `Express` `Next.js` `MySQL`

### Automação e integrações

- Automações de CRM e régua comercial devolvendo **122,4 horas/mês** à operação
- Integrações entre ERP, CRM, WhatsApp, e-mail e dashboards
- Deploy automatizado com GitHub Actions e monitoramento dos sistemas críticos

`TypeScript` `Go` `Python` `Docker` `GitHub Actions` `n8n`

## Segurança aplicada

Não trato segurança como checklist. Ela entra no código e na operação:

- Testes automatizados de autenticação, RBAC, segredo de webhook, rate limit e retenção LGPD nos sistemas que desenvolvo
- MFA, política de senha, sessão segura e revisão de código com foco em AppSec
- Monitoramento, bloqueio de ataques e plano de resposta a incidentes em construção
- Conscientização da equipe contra engenharia social, com caso real apresentado à diretoria

## Stack

<div align="center">

**Backend e dados**<br>
<img src="https://skillicons.dev/icons?i=java,spring,nodejs,ts,express,go,python,postgres,mysql,redis&theme=dark" height="44" alt="Java, Spring, Node.js, TypeScript, Express, Go, Python, PostgreSQL, MySQL, Redis" />

**Frontend**<br>
<img src="https://skillicons.dev/icons?i=react,nextjs,html,css,tailwind&theme=dark" height="44" alt="React, Next.js, HTML, CSS, Tailwind" />

**Infra e DevOps**<br>
<img src="https://skillicons.dev/icons?i=linux,ubuntu,bash,powershell,nginx,docker,git,github,githubactions&theme=dark" height="44" alt="Linux, Ubuntu, Bash, PowerShell, Nginx, Docker, Git, GitHub, GitHub Actions" />

<br>

![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)
![OAuth2 / OIDC](https://img.shields.io/badge/OAuth2_/_OIDC-EB5424?style=flat-square&logo=auth0&logoColor=white)
![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![LGPD](https://img.shields.io/badge/LGPD-009C3B?style=flat-square)
![TOTVS Protheus](https://img.shields.io/badge/TOTVS_Protheus_(ADVPL)-1A3A6B?style=flat-square)
![Microsoft 365](https://img.shields.io/badge/Microsoft_365-0078D4?style=flat-square&logo=microsoft&logoColor=white)

</div>

## Formação e certificações

![Cibersegurança](https://img.shields.io/badge/Tecnólogo-Cibersegurança-1F6FEB?style=flat-square)
![Ciência da Computação](https://img.shields.io/badge/Bacharelado-Ciência_da_Computação_(cursando)-8957E5?style=flat-square)
![Claude Code 101](https://img.shields.io/badge/Anthropic-Claude_Code_101-D97757?style=flat-square&logo=claude&logoColor=white)
![Claude Code in Action](https://img.shields.io/badge/Anthropic-Claude_Code_in_Action-D97757?style=flat-square&logo=claude&logoColor=white)
![Linux Fundamentos](https://img.shields.io/badge/FIAP-Linux_Fundamentos-ED145B?style=flat-square)
![Cloud Fundamentals](https://img.shields.io/badge/FIAP-Cloud_Fundamentals-ED145B?style=flat-square)
![Project Management](https://img.shields.io/badge/IBM-Project_Management_Fundamentals-054ADA?style=flat-square&logo=ibm&logoColor=white)

## Próximos passos

- [ ] Concluir o ERP próprio e virar a chave de projeto para produto
- [ ] MFA em todo o ecossistema e plano de resposta a incidentes testado
- [ ] SIEM com Wazuh monitorando os sistemas críticos
- [ ] **SC-200** · Microsoft Security Operations Analyst
- [ ] Cases públicos com arquitetura e decisões dos sistemas acima

---

<div align="center">

Aberto a conversas sobre **liderança técnica, segurança de aplicações e sistemas que rodam em produção**

[![LinkedIn](https://img.shields.io/badge/Vamos_conversar_no_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/otavioavbelchior/)

</div>
