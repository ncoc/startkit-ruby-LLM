---
description: Workflow mestre para setup completo do ambiente Hyper-Modern Rails em Docker
---

# Setup Hyper-Modern Rails

> Interagir em português pt-br

## Objetivo

Configurar ambiente de desenvolvimento Docker completo para aplicações Rails com:

- **Rails 8** - Framework web
- **Phlex** - Views orientadas a objetos
- **Vite** - Bundling moderno com HMR
- **Tailwind v4** - Utility-first CSS
- **Stimulus** - JavaScript mínimo e reativo
- **RubyUI** - Componentes UI baseados em Phlex
- **Hotwire Morphing** - Updates em tempo real

---

## Arquivos Base Necessários

> [!IMPORTANT]
> Antes de iniciar, certifique-se que estes arquivos existem na raiz:

- `Dockerfile.dev` - Imagem Docker para desenvolvimento
- `compose.yaml` - Orquestração de serviços
- `.agent/` - Pasta com workflows e regras

---

## Workflows por Fase

Execute cada workflow em sequência. Cada fase depende da anterior.

```mermaid
flowchart LR
    A[01-docker] --> B[02-rails]
    B --> C[03-frontend]
    C --> D[04-hotwire]
    D --> E[05-demo]
```

---

### Fase 1: Fundação Docker

```
@01-docker-foundation
```

**Valida** Dockerfile.dev e compose.yaml. Build e verificação.

---

### Fase 2: Rails + Phlex + Vite

```
@02-rails-setup
```

Inicializa projeto Rails 8, instala Vite e configura Phlex com layouts.

---

### Fase 3: Frontend Stack

```
@03-frontend-stack
```

Configura Tailwind CSS v4, Stimulus com auto-registro e RubyUI components.

---

### Fase 4: Hotwire Morphing

```
@04-hotwire-morphing
```

Configura Turbo Morphing para atualizações de página eficientes.

---

### Fase 5: Página Demo

```
@05-demo-page
```

Cria página demonstrativa verificando todas as dependências.

---

## Regras para Execução por LLM

> [!CAUTION]
> Seguir EXATAMENTE as instruções. NÃO adicionar, remover ou modificar código além do especificado.

1. **Executar workflows em ordem** - Não pular fases
2. **Aguardar verificação** - Só avançar se checklist passar
3. **Usar versões especificadas** - Não atualizar automaticamente
4. **Criar arquivos exatos** - Copiar código literal, sem adaptações
5. **Parar em erro** - Reportar e aguardar instrução

---

## Quick Start

```bash
# 1. Verificar arquivos base
ls Dockerfile.dev compose.yaml

# 2. Executar workflows em sequência
# @01-docker-foundation
# @02-rails-setup
# @03-frontend-stack
# @04-hotwire-morphing
# @05-demo-page
```

---

## Verificação Final

```bash
docker compose exec web bin/dev
```

Acessar http://localhost:3000 - página demo deve mostrar toda a stack funcionando.

---

## Documentação de Referência

- **Regras LLM:** `agent/rules/agent-ruby.md`
- **Workflows:** `agent/workflows/`

## Próximo Workflow

Após fundação Docker validada, executar: `@01-docker-foundation`