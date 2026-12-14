# Olá! Eu sou Ricardo Dias 👋

### Estudante de Análise e Desenvolvimento de Sistemas | Estagiário de TI no ITI

Sou estudante de Análise e Desenvolvimento de Sistemas no **UniCEUB** e atuo como estagiário de TI no **Instituto Nacional de Tecnologia da Informação (ITI)**. No estágio, tenho contato com monitoramento no Grafana, apoio à Autoridade Certificadora Raiz, homologação de certificados digitais e atividades de virtualização de servidores.

Tenho interesse em **DevOps, infraestrutura, observabilidade e desenvolvimento backend**. Utilizo Python para desenvolver aplicações e automatizações, e venho aprofundando meus conhecimentos em Linux, Docker, monitoramento e práticas de CI/CD.

Gosto de compreender os problemas desde a arquitetura até a implementação, valorizando segurança, código organizado, testes automatizados e documentação.

## 🛠️ Tecnologias e ferramentas

**Backend**
- Python
- FastAPI
- SQLAlchemy
- Pydantic

**Banco de dados**
- PostgreSQL
- SQL
- Alembic

**Infraestrutura e observabilidade**
- Linux
- Docker e Docker Compose
- Kubernetes e kind
- Prometheus
- Grafana
- Alertmanager
- Git e GitHub

**Qualidade e automação**
- Pytest
- Ruff
- GitHub Actions
- Integração contínua (CI)
- Ansible (em estudo)

## 🚀 Projetos em destaque

### [InfraWatch](https://github.com/ricardodiass/infrawatch)

[![InfraWatch CI](https://github.com/ricardodiass/infrawatch/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ricardodiass/infrawatch/actions/workflows/ci.yml)

Plataforma de monitoramento de infraestrutura desenvolvida com Python. Reúne coleta de métricas Linux, monitoramento HTTP/HTTPS e inspeção de certificados TLS, integrando **Prometheus, Grafana e Alertmanager**.

- Coleta de CPU, memória, armazenamento e uptime.
- Monitoramento de disponibilidade, latência e vencimento de certificados TLS.
- API com FastAPI e PostgreSQL.
- Interface web local para consultar o agente e cadastrar, pausar, reativar ou excluir serviços monitorados com segurança.
- Dashboards no Grafana e notificações de alertas pelo Discord.
- Execução dos serviços com Docker Compose, testes automatizados e CI.

**Demonstração:** o painel é executado localmente. O [README do projeto](https://github.com/ricardodiass/infrawatch#readme) apresenta outras capturas de tela, arquitetura e instruções de execução.

### [Alert Router](https://github.com/ricardodiass/alert-router)

[![Alert Router CI](https://github.com/ricardodiass/alert-router/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ricardodiass/alert-router/actions/workflows/ci.yml)

Serviço desenvolvido com **Python e FastAPI** que recebe alertas do Prometheus Alertmanager e encaminha notificações para o Discord, diferenciando eventos ativos (`firing`) e resolvidos (`resolved`).

- Monitoramento de contêineres com **Prometheus, Alertmanager e cAdvisor**.
- Regras de memória específicas para cada serviço, com limites configurados por contêiner.
- Notificações no Discord por webhook, com tratamento de falhas e tentativas de reenvio pelo Alertmanager.
- Execução integrada com Docker Compose.
- Testes automatizados com Pytest e CI pelo GitHub Actions.

O [README do projeto](https://github.com/ricardodiass/alert-router#readme) apresenta a arquitetura, configuração do laboratório, endpoints e instruções para executar os testes.

### [Kubernetes CLI](https://github.com/ricardodiass/kubernetes-cli)

[![Kubernetes CLI CI](https://github.com/ricardodiass/kubernetes-cli/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ricardodiass/kubernetes-cli/actions/workflows/ci.yml)

Ferramenta de linha de comando desenvolvida em Python para consultar Pods de um cluster Kubernetes e exibir as imagens utilizadas pelos contêineres.

- Lista Pods de todos os namespaces ou filtra por namespace.
- Utiliza o contexto e as credenciais configurados no kubeconfig local.
- Consulta a API do Kubernetes em modo somente leitura.
- Inclui arquivos de exemplo para laboratório local com **kind**.
- Possui testes com Pytest, análise com Ruff e CI para Python 3.10 e 3.12.

O [README do projeto](https://github.com/ricardodiass/kubernetes-cli#readme) apresenta a instalação, configuração de acesso ao cluster e exemplos de uso.

### [Personal Assistant](https://github.com/ricardodiass/personal-assistant)

Aplicação para organização de tarefas e gestão financeira, desenvolvida com Python, FastAPI e PostgreSQL. A integração com WhatsApp está planejada, mas ainda não foi concluída.

**Demonstração:** [Abrir painel online](https://personal-assistant-demo.onrender.com/dashboard) — somente leitura, com dados fictícios.

### [Khoda](https://github.com/ricardodiass/Khoda)

Plataforma de gestão para varejo, com catálogo de produtos, fornecedores, controle de estoque, pedidos e relatórios, desenvolvida com Python, FastAPI e PostgreSQL.

**Aplicação:** [Acessar Khoda](https://khoda-admin.onrender.com/).

### [Khoda Storefront](https://github.com/ricardodiass/khoda-storefront)

Loja virtual independente, com catálogo público, carrinho e integração autenticada com o sistema administrativo Khoda.

**Aplicação:** [Acessar Khoda Storefront](https://khoda-storefront.onrender.com/).

## 📚 Atualmente estudando

- Linux e administração de sistemas.
- Docker, Ansible e automação de infraestrutura.
- Monitoramento, observabilidade e gestão de alertas.
- Práticas DevOps, CI/CD e infraestrutura como código.
- Desenvolvimento backend e arquitetura de APIs com Python.

## 🎯 Objetivo profissional

Construir minha carreira em **DevOps e infraestrutura**, aprofundando conhecimentos em Linux, redes, automação, observabilidade e segurança da informação. Tenho interesse no desenvolvimento de **scripts e ferramentas de automação com Python**, aplicando programação para otimizar processos, integrar serviços e simplificar atividades operacionais. Busco unir essas competências para contribuir com ambientes mais confiáveis, seguros e eficientes.

## 📬 Contato

- **LinkedIn:** [Ricardo Dias](https://www.linkedin.com/in/ricardo-dias-b99040325/)
- **GitHub:** [@ricardodiass](https://github.com/ricardodiass)

---

**Obrigado por visitar meu perfil!**
