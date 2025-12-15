---
description: Configura Hotwire com Turbo Morphing para atualizações em tempo real
---

# Hotwire (Turbo Morphing)

> Interagir em português pt-br

## Pré-requisitos

- [ ] Workflow `@03-frontend-stack` completado
- [ ] Verificação: Console mostra "Stimulus iniciado!"

---

## 1. Instalar Turbo

```bash
docker compose exec web bash

bundle add turbo-rails --version "~> 2.0"
bundle add stimulus-rails --version "~> 1.3"

bin/rails turbo:install
bin/rails stimulus:install

yarn add @hotwired/turbo-rails@^8.0

exit
```

---

## 2. [MODIFICAR] app/frontend/entrypoints/application.js

Substituir conteúdo por:

```javascript
import "@hotwired/turbo-rails"
import { Application } from "@hotwired/stimulus"
import { registerControllers } from "stimulus-vite-helpers"

// Start Stimulus
const application = Application.start()
window.Stimulus = application

// Auto-register controllers
const controllers = import.meta.glob("../controllers/**/*_controller.js", { eager: true })
registerControllers(application, controllers)

console.log("Hotwire (Turbo + Stimulus) iniciado!")
```

---

## 3. [MODIFICAR] app/views/layouts/application_layout.rb

Adicionar meta tags de Turbo Morphing no head (após viewport, antes do title):

```ruby
head do
  meta(charset: "utf-8")
  meta(name: "viewport", content: "width=device-width, initial-scale=1")
  
  # Turbo Morphing - OBRIGATÓRIO
  meta(name: "turbo-refresh-method", content: "morph")
  meta(name: "turbo-refresh-scroll", content: "preserve")
  
  title { "Hyper Rails App" }
  # resto...
end
```

---

## 4. Padrões de Uso

### Model com Broadcasts

```ruby
class Card < ApplicationRecord
  belongs_to :board, touch: true
  broadcasts_refreshes
end
```

### View com Subscription

```ruby
class Views::Boards::ShowView < Views::Base
  def initialize(board:)
    @board = board
  end
  
  def view_template
    turbo_stream_from(@board)
    
    div(id: dom_id(@board)) do
      # conteúdo
    end
  end
end
```

### Elementos Permanentes

```ruby
div(data: { turbo_permanent: true }) do
  # Modais, popovers - não afetados pelo morphing
end
```

---

## Verificação Obrigatória

### Checklist

- [ ] Meta tags presentes no head (inspecionar HTML)
- [ ] Console mostra "Hotwire (Turbo + Stimulus) iniciado!"
- [ ] Navegação entre páginas é suave
- [ ] Forms submetem sem reload completo

---

## Próximo Workflow

Após Hotwire configurado, executar: `@05-demo-page`