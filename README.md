# 🚀 Hyper-Modern Rails Starterkit

![Hyper-Modern Rails](assets/images/cover.png)

#Introdução

## Por que Ruby On Rails com LLM?

No ecossistema JavaScript/TypeScript e React, a flexibilidade excessiva torna-se um obstáculo para a IA Generativa. Como existem infinitas formas de gerenciar estado ou configurar componentes, o mesmo prompt pode gerar três arquiteturas diferentes em momentos distintos. Essa fragmentação obriga o desenvolvedor a gastar tempo precioso corrigindo e padronizando o que o modelo entrega, transformando a ajuda da IA em dívida técnica.

O Ruby on Rails elimina esse ruído impondo "Convention over Configuration". Ao limitar o escopo de decisão com padrões rígidos, ele força o LLM a seguir um "caminho feliz" único e consolidado. Isso reduz drasticamente a alucinação de padrões: a IA não precisa adivinhar a estrutura do projeto, ela apenas preenche a lógica de negócio dentro de trilhos pré-estabelecidos e consistentes.

O resultado é eficiência na revisão, que é o verdadeiro gargalo do desenvolvimento assistido. A legibilidade natural do Ruby permite validar a lógica instantaneamente, enquanto em stacks mais verbosas você perderia tempo debugando configurações. Usar Rails com LLM é garantir que a IA atue como um especialista focado no produto, e não como um gerador aleatório de boilerplate.

## Referências

https://evilmartians.com/

https://evilmartians.com/chronicles/vibe-coding-in-style-dot-md

https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl

**RubyUI**

https://rubyui.dev/

Workshop Tropical 2025 (Jackson Pires): Front-end moderno com Ruby on Rails: Hotwire, RubyUI e Phlex

https://www.youtube.com/watch?v=4dXtI4QyT6Y


---

### Projeto de estudo

Starterkit para criar projetos Rails 8 com stack moderna usando Docker e automação via LLM.

--- 

## Stack Tecnológica

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| Ruby | 3.3.6 | Linguagem |
| Rails | 8.0 | Framework web |
| Phlex | 2.x | Views orientadas a objetos |
| Vite | 5.x | Bundling com HMR |
| Tailwind CSS | 4.0 | Utility-first CSS |
| Stimulus | 3.x | JavaScript reativo |
| RubyUI | 1.x | Componentes UI |
| Hotwire | Turbo Morphing | Updates em tempo real |

---

## Pré-requisitos

- **Docker Desktop** instalado e rodando
- **IDE Google Antigravity** (ou compatível com workflows LLM)

> ⚠️ Ruby e Node.js NÃO precisam estar instalados localmente - tudo roda no Docker.

---

## Quick Start

### 1. Copiar starterkit para nova pasta

```bash
cp -r startkit-ruby-llm meu-novo-projeto
cd meu-novo-projeto
```

### 2. Abrir na IDE Google Antigravity

Renomeie a pasta `agent` para `.agent`.

A pasta `.agent/` contém os workflows que a LLM executará automaticamente.

A pasta `.agent/rules/` contém as regras de código que a LLM segue automaticamente. Seria seu agente Dev especialista em Ruby, neste caso aplicado ao workspace.

A pasta `.agent/workflows/` contém os workflows que a LLM executará automaticamente. Esses workflows são os que a LLM executa para configurar o projeto, validos somente para o workspace e start do projeto. **Recomendado** exlcuir workflows após o start do projeto.

### 3. Executar workflow master

Na IDE, peça à LLM para executar:

```
@00-setup-hyper-rails
```

Este workflow mostra a visão geral e guia a execução dos sub-workflows:

```
@01-docker-foundation  → Build Docker
@02-rails-setup        → Rails + Phlex + Vite
@03-frontend-stack     → Tailwind + Stimulus + RubyUI
@04-hotwire-morphing   → Turbo Morphing
@05-demo-page          → Página demonstrativa
```

### 4. Acessar aplicação

```bash
docker compose exec web bin/dev
```

Abrir http://localhost:3000

---

## Estrutura do Starterkit

```
projeto/
├── .agent/                    # Configurações da LLM (obrigatório para Antigravity)
│   ├── rules/
│   │   └── agent-ruby.md      # Regras e padrões de código
│   └── workflows/
│       ├── 00-setup-hyper-rails.md   # Orquestrador (iniciar por aqui)
│       ├── 01-docker-foundation.md   # Build Docker
│       ├── 02-rails-setup.md         # Rails + Phlex + Vite
│       ├── 03-frontend-stack.md      # Tailwind + Stimulus + RubyUI
│       ├── 04-hotwire-morphing.md    # Turbo Morphing
│       └── 05-demo-page.md           # Página demo
├── Dockerfile                 # Produção (Kamal)
├── Dockerfile.dev             # Desenvolvimento
├── compose.yaml               # Orquestração Docker
└── README.md                  # Esta documentação
```

---

## Sobre a pasta `.agent/`

A pasta `.agent/` é um **requisito da IDE Google Antigravity** para que a LLM reconheça e aplique:

- **Rules** (`rules/`) - Regras de código e padrões que a LLM segue automaticamente
- **Workflows** (`workflows/`) - Sequências de passos executáveis via `@nome-do-workflow`

> 💡 Ao digitar `@00-setup-hyper-rails` no chat da IDE, a LLM lê o workflow e executa os passos definidos.

---

## Dockerfiles

| Arquivo | Uso | Quando usar |
|---------|-----|-------------|
| `Dockerfile.dev` | Desenvolvimento | `docker compose up` (local) |
| `Dockerfile` | Produção | Deploy com Kamal |

---

## Comandos Úteis

```bash
# Subir ambiente de desenvolvimento
docker compose up -d

# Entrar no container
docker compose exec web bash

# Iniciar servidor Rails + Vite
docker compose exec web bin/dev

# Console Rails
docker compose exec web bin/rails c

# Ver logs
docker compose logs -f web

# Parar containers
docker compose down
```

---

## Fluxo de Implementação

```mermaid
graph LR
    A[Copiar starterkit] --> B[Abrir no Antigravity]
    B --> C["Executar @00-setup-hyper-rails"]
    C --> D[LLM executa 01 → 02 → 03 → 04 → 05]
    D --> E[🎉 Projeto pronto!]
```

---

## Verificação Final

Após executar todos os workflows, a página demo em http://localhost:3000 deve mostrar:

- ✅ Gradient background (Tailwind v4)
- ✅ Cards com hover effects
- ✅ Contador interativo (Stimulus)
- ✅ Botões coloridos (RubyUI)
- ✅ Ícones (Heroicons + Lucide)
- ✅ Console sem erros


---

### www.ncoc.com.br

---

## Licença

MIT
