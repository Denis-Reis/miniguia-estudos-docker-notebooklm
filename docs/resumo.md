# 📑 Resumo de Estudos — Docker

## O que é Docker?

Docker é uma plataforma de virtualização em nível de sistema operacional que permite empacotar aplicações e suas dependências em containers isolados.

Seu principal objetivo é garantir que uma aplicação funcione da mesma maneira em qualquer ambiente.

---

## Como funciona?

O Docker compartilha o Kernel do sistema operacional hospedeiro e executa aplicações dentro de containers leves.

Ao contrário das Máquinas Virtuais, não é necessário iniciar um sistema operacional completo para cada aplicação.

---

## Principais Componentes

- Docker Engine
- Docker Images
- Containers
- Docker Registry
- Docker Hub
- Volumes
- Networks

---

## Vantagens

- Portabilidade
- Rapidez
- Baixo consumo de recursos
- Facilidade para CI/CD
- Padronização de ambientes

---

## Casos de Uso

- Desenvolvimento local
- Testes automatizados
- Deploy de aplicações
- Microserviços
- Containers para bancos de dados

---

## Boas Práticas

- Utilizar imagens leves.
- Utilizar `.dockerignore`.
- Evitar utilizar `latest`.
- Não executar containers como root.
- Utilizar Volumes para persistência.
- Utilizar Multi-stage Builds.

---

## Próximos Estudos

Após aprender Docker, o próximo passo recomendado é estudar:

1. Docker Compose
2. Kubernetes
3. GitHub Actions
4. Terraform
5. Azure Container Apps
6. Azure Kubernetes Service (AKS)