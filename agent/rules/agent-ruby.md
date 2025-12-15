---
trigger: always_on
---

# Setup Hyper-Modern Rails (Reprodutibilidade)

> Interagir em português pt-br

## Description

Configura um projeto Rails Hyper-Modern (Rails 8, Phlex, Vite, Tailwind v4, Stimulus, RubyUI, Hotwire Morphing) usando Docker.

---

## 1. Pré-requisitos

- Docker Desktop instalado e rodando
- Nenhuma outra dependência local é necessária (Ruby/Node não precisam estar instalados no host)

---

## 2. Estrutura do Projeto

Certifique-se que os arquivos de configuração principais estão presentes:

- `Dockerfile`: Ruby 3.3.6, Node.js 20, Yarn
- `compose.yaml`: Define os serviços `web` (App) e `postgres`

---

## 3. Comandos de Inicialização

```bash
# 1. Construir e subir os containers
docker compose up -d

# 2. Acompanhar logs
docker compose logs -f web

# 3. Setup do Banco de Dados
docker compose exec web bin/rails db:prepare
```

---

## 4. Configuração do Tailwind CSS v4

### A. Pacotes Necessários

```bash
yarn add tailwindcss @tailwindcss/postcss autoprefixer --dev
```

### B. PostCSS Config (`postcss.config.cjs`)

```javascript
module.exports = {
  plugins: {
    '@tailwindcss/postcss': {}, // NÃO use 'tailwindcss': {}
    autoprefixer: {},
  },
}
```

### C. CSS Entrypoint (`app/frontend/entrypoints/application.css`)

```css
@import "tailwindcss";

/* Custom styles abaixo */
```

> [!WARNING]
> **NÃO use** `@tailwind base;`, `@tailwind components;`, `@tailwind utilities;` - isso é sintaxe do v3!

---

## 5. Configuração do Phlex

### A. Instalação

```bash
bundle add phlex-rails
bin/rails g phlex:install
```

### B. Namespace e Estrutura

```
app/views/
├── base.rb                    # Classe base
├── layouts/
│   └── application_layout.rb  # Layout principal
├── clouds/
│   ├── index_view.rb
│   └── show_view.rb
```

### C. Classe Base (`app/views/base.rb`)

```ruby
# frozen_string_literal: true

module Views
  class Base < Phlex::HTML
    include Phlex::Rails::Helpers::Routes
    include Phlex::Rails::Helpers::CSRFMetaTags
    include Phlex::Rails::Helpers::ContentFor
    include RubyUI
    
    # Registrar helpers do Vite
    if Rails.application.config.respond_to?(:vite)
      register_output_helper :vite_client_tag
      register_output_helper :vite_javascript_tag
      register_output_helper :vite_stylesheet_tag
    end
    
    def around_template(&)
      super
    end
  end
end
```

### D. Layout Principal (`app/views/layouts/application_layout.rb`)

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
            
            # Turbo Morphing - OBRIGATÓRIO
            meta(name: "turbo-refresh-method", content: "morph")
            meta(name: "turbo-refresh-scroll", content: "preserve")
            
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

## 6. Configuração do RubyUI

### A. Instalação

```bash
bundle add ruby_ui tailwind_merge
```

### B. Inicializador (`config/initializers/ruby_ui.rb`)

```ruby
module RubyUI
  extend Phlex::Kit
end

# Inflector para manter RubyUI em maiúsculas
Rails.autoloaders.main.inflector.inflect(
  "ruby_ui" => "RubyUI"
)

# Autoload de componentes
Rails.autoloaders.main.push_dir(
  "#{Rails.root}/app/components/ruby_ui", namespace: RubyUI
)
```

### C. Base Component (`app/components/ruby_ui/base.rb`)

```ruby
require "tailwind_merge"

module RubyUI
  class Base < Phlex::HTML
    TAILWIND_MERGER = ::TailwindMerge::Merger.new.freeze

    attr_reader :attrs

    def initialize(**user_attrs)
      @attrs = mix(default_attrs, user_attrs)
      @attrs[:class] = TAILWIND_MERGER.merge(@attrs[:class]) if @attrs[:class]
    end

    private

    def default_attrs
      {}
    end
  end
end
```

### D. Instalando Componentes

```bash
# Instalar componentes necessários
rails g ruby_ui:component Card
rails g ruby_ui:component Button
rails g ruby_ui:component Badge
rails g ruby_ui:component Table
rails g ruby_ui:component Tabs
```

---

## 7. Configuração do Hotwire (Turbo Morphing)

### A. Instalação

```bash
bundle add turbo-rails stimulus-rails
bin/rails turbo:install
bin/rails stimulus:install
```

### B. Meta Tags no Layout

Já configuradas no `application_layout.rb`:

```ruby
meta(name: "turbo-refresh-method", content: "morph")
meta(name: "turbo-refresh-scroll", content: "preserve")
```

### C. Model com Broadcasts

```ruby
class Card < ApplicationRecord
  belongs_to :board, touch: true
  broadcasts_refreshes  # Broadcast refresh quando card muda
end

class Board < ApplicationRecord
  has_many :cards
  broadcasts_refreshes  # Broadcast quando board muda
end
```

### D. View com Subscription (Phlex)

```ruby
class Views::Boards::ShowView < Views::Base
  include Phlex::Rails::Helpers::TurboStreamFrom
  include Phlex::Rails::Helpers::DomId
  
  def initialize(board:)
    @board = board
  end
  
  def view_template
    # Subscribe para updates em tempo real
    turbo_stream_from(@board)
    
    div(id: dom_id(@board)) do
      @board.cards.each do |card|
        render CardComponent.new(card: card)
      end
    end
  end
end
```

### E. Turbo Frame com Morphing

```ruby
turbo_frame_tag("my-frame", refresh: "morph", src: "/my_frame") do
  # Conteúdo
end

# Ou em Phlex
turbo_frame(id: "my-frame", refresh: "morph", src: "/my_frame") do
  # Conteúdo
end
```

### F. Elementos Permanentes

Para elementos que não devem ser afetados pelo morphing:

```ruby
div(data: { turbo_permanent: true }) do
  # Modais abertos, popovers, etc.
end
```

---

## 8. Configuração do Stimulus com Vite

### A. Instalação do Helper

```bash
yarn add stimulus-vite-helpers
```

### B. Application.js (`app/frontend/entrypoints/application.js`)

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
```

### C. Estrutura de Controllers

```
app/frontend/
├── entrypoints/
│   ├── application.js
│   └── application.css
├── controllers/
│   ├── hello_controller.js
│   ├── upload_controller.js
│   └── modal_controller.js
└── styles/
```

### D. Exemplo de Controller

```javascript
// app/frontend/controllers/hello_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["output"]
  static values = { name: String }
  
  connect() {
    console.log("Hello controller connected!")
  }
  
  greet() {
    this.outputTarget.textContent = `Hello, ${this.nameValue}!`
  }
}
```

---

## 9. Configuração do Vite

### A. Vite Config (`config/vite.json`)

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

### B. Vite Config JS (`vite.config.ts`)

```typescript
import { defineConfig } from 'vite'
import RubyPlugin from 'vite-plugin-ruby'

export default defineConfig({
  plugins: [
    RubyPlugin(),
  ],
})
```

### C. Docker Compose - Porta exposta

```yaml
services:
  web:
    ports:
      - "3000:3000"
      - "3036:3036"  # Vite HMR
```

---

## 10. Estrutura Modular (Domains)

### A. Estrutura

```
domains/
├── billing/
│   ├── models/
│   │   └── invoice.rb
│   └── views/
│       └── invoices/
├── notifications/
│   ├── models/
│   └── jobs/
```

### B. Autoload Config (`config/application.rb`)

```ruby
module HyperRails
  class Application < Rails::Application
    # Autoload domains
    config.autoload_paths += Dir[Rails.root.join("domains/*/models")]
    config.autoload_paths += Dir[Rails.root.join("domains/*/views")]
    config.autoload_paths += Dir[Rails.root.join("domains/*/jobs")]
  end
end
```

---

## 11. Checklist de Verificação

Após configurar, verifique:

- [ ] `docker compose up -d` inicia sem erros
- [ ] Vite HMR funciona (edite CSS e veja mudança instantânea)
- [ ] Tailwind classes funcionam
- [ ] Phlex views renderizam corretamente
- [ ] RubyUI components carregam
- [ ] Stimulus controllers conectam (console.log)
- [ ] Turbo Morphing funciona (edite model e veja refresh)

### Comandos de Verificação

```bash
# Logs do app
docker compose logs -f web

# Console Rails
docker compose exec web bin/rails c

# Verificar assets
docker compose exec web bin/vite info
```

---

## 12. Helpers do Phlex

No Phlex, helpers do Rails não são automaticamente disponibilizados. Você precisa registrá-los:

**Helpers comuns:**
```ruby
# Em app/views/base.rb
register_value_helper :dom_id           # Para gerar IDs de elementos
register_output_helper :turbo_stream_from  # Para Turbo Streams
register_output_helper :link_to         # Para links
register_output_helper :form_with       # Para formulários

Helpers que NÃO existem como módulos:

❌ Phlex::Rails::Helpers::DomId - use register_value_helper :dom_id
❌ Phlex::Rails::Helpers::LinkTo - use register_output_helper :link_to
❌ Phlex::Rails::Helpers::FormWith - use register_output_helper :form_with



## 13. Troubleshooting

### Vite não conecta

```bash
# Verificar se porta está exposta
docker compose port web 3036

# Reiniciar Vite
docker compose exec web bin/vite dev
```

### Tailwind não aplica estilos

1. Verificar `postcss.config.cjs` usa `@tailwindcss/postcss`
2. Verificar CSS usa `@import "tailwindcss"`
3. Verificar classes estão no content do Tailwind

### Stimulus controller não conecta

1. Verificar nome do arquivo: `nome_controller.js`
2. Verificar `data-controller="nome"` no HTML
3. Verificar import no `application.js`

### Turbo Morphing não atualiza

1. Verificar meta tags no head
2. Verificar `broadcasts_refreshes` no model
3. Verificar `turbo_stream_from` na view
