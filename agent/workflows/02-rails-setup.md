---
description: Configura Rails 8 com Phlex e Vite no container Docker
---

# Rails + Phlex + Vite Setup

> Interagir em português pt-br

## Pré-requisitos

- [ ] Workflow `@01-docker-foundation` completado
- [ ] Verificação: `docker compose ps` mostra containers rodando

---

## 1. Criar Projeto Rails

> [!IMPORTANT]
> Executar comandos dentro do container.

```bash
# Entrar no container
docker compose exec web bash

# Criar projeto Rails 8 (sem asset pipeline tradicional)
rails new . --database=postgresql --skip-asset-pipeline --skip-javascript --force

# Sair do container
exit
```

---

## 2. Instalar Vite

```bash
docker compose exec web bash

# Adicionar vite_rails
bundle add vite_rails --version "~> 3.0"

# Adicionar foreman (gerencia Rails + Vite)
bundle add foreman --version "~> 0.88" --group development

# Instalar Vite
bundle exec vite install

# Instalar dependências JS
yarn install

exit
```

---

## 3. Configurar Vite

### [CRIAR/SOBRESCREVER] config/vite.json

```json
{
  "all": {
    "watchAdditionalPaths": []
  },
  "development": {
    "autoBuild": true,
    "host": "0.0.0.0",
    "port": 3036,
    "publicOutputDir": "vite-dev",
    "hmr": {
      "host": "localhost",
      "port": 3036,
      "clientPort": 3036
    }
  },
  "test": {
    "autoBuild": true,
    "publicOutputDir": "vite-test"
  }
}
```

### [CRIAR/SOBRESCREVER] vite.config.ts

```typescript
import { defineConfig } from 'vite'
import RubyPlugin from 'vite-plugin-ruby'

export default defineConfig({
  plugins: [
    RubyPlugin(),
  ],
})
```

---

## 4. Configurar Inicialização (Foreman)

> [!IMPORTANT]
> Configuração crítica para funcionamento do Docker e HMR.

### [CRIAR/SOBRESCREVER] Procfile.dev

```
web: bin/rails s -p 3000 -b 0.0.0.0
vite: bin/vite dev
```

### [CRIAR/SOBRESCREVER] bin/dev

```ruby
#!/usr/bin/env ruby
exec "bundle", "exec", "foreman", "start", "-f", "Procfile.dev"
```

---

## 5. Instalar Phlex

```bash
docker compose exec web bash

# Adicionar Phlex
bundle add phlex-rails --version "~> 2.0"

# Gerar estrutura
bin/rails g phlex:install

exit
```

---

## 6. Estrutura Phlex

### [CRIAR/SOBRESCREVER] app/views/base.rb

```ruby
# frozen_string_literal: true

module Views
  class Base < Phlex::HTML
    include Phlex::Rails::Helpers::Routes
    include Phlex::Rails::Helpers::CSRFMetaTags
    include Phlex::Rails::Helpers::ContentFor
    
    # Registrar helpers do Vite
    if Rails.application.config.respond_to?(:vite)
      register_output_helper :vite_client_tag
      register_output_helper :vite_javascript_tag
      register_output_helper :vite_stylesheet_tag
    end
    
    # Registrar helpers úteis do Rails
    register_value_helper :dom_id
    register_output_helper :turbo_stream_from
    
    def around_template(&)
      super
    end
  end
end
```

### [CRIAR/SOBRESCREVER] app/views/layouts/application_layout.rb

```ruby
# frozen_string_literal: true

module Views
  module Layouts
    class ApplicationLayout < Phlex::HTML
      include Phlex::Rails::Layout
      include Phlex::Rails::Helpers::CSRFMetaTags
      include Phlex::Rails::Helpers::CSPMetaTag
      
      # Vite helpers
      register_output_helper :vite_client_tag
      register_output_helper :vite_javascript_tag
      register_output_helper :vite_stylesheet_tag

      def view_template(&)
        doctype
        html(lang: "pt-BR") do
          head do
            meta(charset: "utf-8")
            meta(name: "viewport", content: "width=device-width, initial-scale=1")
            
            title { "Hyper Rails App" }
            
            csp_meta_tag
            csrf_meta_tags
            
            # Vite Assets
            vite_client_tag
            vite_stylesheet_tag("application")
          end
          
          body(class: "min-h-screen bg-background antialiased") do
            main(&)
            
            vite_javascript_tag("application")
          end
        end
      end
    end
  end
end
```

---

## 7. Configurar Layout no Controller

> [!IMPORTANT]
> Etapa obrigatória para evitar conflito entre layout Phlex e ERB.

### Remover Layout ERB

```bash
docker compose exec web rm -f app/views/layouts/application.html.erb
```

### [MODIFICAR] app/controllers/application_controller.rb

Substituir conteúdo por:

```ruby
class ApplicationController < ActionController::Base
  # Only allow modern browsers
  allow_browser versions: :modern
  
  # Usar layout Phlex como padrão
  layout -> { Views::Layouts::ApplicationLayout }
end
```

---

## 8. Entrypoints Vite

### [CRIAR/SOBRESCREVER] app/frontend/entrypoints/application.js

```javascript
console.log("Vite + Rails funcionando!")
```

### [CRIAR/SOBRESCREVER] app/frontend/entrypoints/application.css

```css
/* Placeholder - Tailwind será configurado no próximo workflow */
body {
  font-family: system-ui, sans-serif;
}
```

---

## 9. Setup do Banco

```bash
docker compose exec web bin/rails db:prepare
```

---

## Verificação Obrigatória

```bash
docker compose exec web bin/dev
```

### Checklist

- [ ] App acessível em http://localhost:3000
- [ ] Console do browser mostra "Vite + Rails funcionando!"
- [ ] Sem erros no terminal

---

## Próximo Workflow

Após Rails + Phlex + Vite prontos, executar: `@03-frontend-stack`