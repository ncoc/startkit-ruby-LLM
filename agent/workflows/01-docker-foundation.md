---
description: Valida a fundação Docker para desenvolvimento Hyper-Modern Rails
---

# Docker Foundation

> Interagir em português pt-br

## Pré-requisitos

- Docker Desktop instalado e rodando
- Arquivos base existentes:
  - `Dockerfile.dev` - Imagem de desenvolvimento
  - `compose.yaml` - Orquestração dos serviços

---

## Arquivos Base (Já Devem Existir)

> [!IMPORTANT]
> Os arquivos abaixo devem existir na raiz do projeto antes de executar este workflow.
> Se não existirem, copie-os do template ou crie manualmente.

### Dockerfile.dev

```dockerfile
# syntax=docker/dockerfile:1
# Dockerfile.dev - Ambiente de Desenvolvimento

ARG RUBY_VERSION=3.3.6
FROM docker.io/library/ruby:$RUBY_VERSION-slim

WORKDIR /app

RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y \
    curl libjemalloc2 libvips postgresql-client \
    build-essential git libpq-dev libyaml-dev pkg-config && \
    curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y nodejs && \
    npm install -g yarn && \
    ln -s /usr/lib/$(uname -m)-linux-gnu/libjemalloc.so.2 /usr/local/lib/libjemalloc.so && \
    rm -rf /var/lib/apt/lists /var/cache/apt/archives

ENV RAILS_ENV="development" \
    BUNDLE_PATH="/usr/local/bundle" \
    LD_PRELOAD="/usr/local/lib/libjemalloc.so"

RUN gem install rails -v '~> 8.0'

EXPOSE 3000 3036

CMD ["tail", "-f", "/dev/null"]
```

### compose.yaml

```yaml
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.dev
    command: /app/bin/dev
    volumes:
      - .:/app
      - bundle_cache:/usr/local/bundle
    ports:
      - "3000:3000"
      - "3036:3036"
    environment:
      - DATABASE_URL=postgres://postgres:password@postgres:5432/app_development
    depends_on:
      - postgres

  postgres:
    image: postgres:16-alpine
    environment:
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres_data:
  bundle_cache:
```

---

## Comandos de Inicialização

> [!IMPORTANT]
> Executar na ordem exata. Aguardar cada comando completar antes do próximo.

```bash
# 1. Construir imagem Docker
docker compose build

# 2. Subir containers em background
docker compose up -d

# 3. Verificar containers rodando
docker compose ps
```

---

## Verificação Obrigatória

> [!CAUTION]
> Executar TODOS os comandos abaixo. Se algum falhar, PARAR e reportar erro.

### 1. Containers Ativos

```bash
docker compose ps
```

**Esperado:** Containers `web` e `postgres` com status `Up`

### 2. Versão Ruby

```bash
docker compose exec web ruby -v
```

**Esperado:** `ruby 3.3.6`

### 3. Versão Node

```bash
docker compose exec web node -v
```

**Esperado:** `v20.x.x`

### 4. Versão Yarn

```bash
docker compose exec web yarn -v
```

**Esperado:** `1.x.x` ou superior

### Checklist

- [ ] `docker compose ps` → containers `web` e `postgres` rodando
- [ ] `ruby -v` → 3.3.6
- [ ] `node -v` → 20.x
- [ ] `yarn -v` → versão instalada

---

## Próximo Workflow

Após fundação Docker validada, executar: `@02-rails-setup`