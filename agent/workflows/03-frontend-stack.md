---
description: Configura Tailwind CSS v4, Stimulus e RubyUI
---

# Frontend Stack (Tailwind v4 + Stimulus + RubyUI)

> Interagir em português pt-br

## Pré-requisitos

- [ ] Workflow `@02-rails-setup` completado
- [ ] Verificação: App acessível em http://localhost:3000

---

## 1. Tailwind CSS v4

### A. Instalar Pacotes

```bash
docker compose exec web bash

yarn add tailwindcss@^4.0 @tailwindcss/postcss@^4.0 autoprefixer@^10.4 @tailwindcss/forms@^0.5 @tailwindcss/typography@^0.5 tw-animate-css@^1.0 --dev

exit
```

### B. [CRIAR/SOBRESCREVER] postcss.config.cjs

```javascript
module.exports = {
  plugins: {
    '@tailwindcss/postcss': {},
    autoprefixer: {},
  },
}
```

> [!WARNING]
> NÃO use `'tailwindcss': {}` - isso é sintaxe antiga!

### C. [CRIAR/SOBRESCREVER] app/frontend/entrypoints/application.css

```css
@import "tailwindcss";
@import "tw-animate-css";
@plugin "@tailwindcss/forms";
@plugin "@tailwindcss/typography";

/* ===========================================
   Theme Variables - Paleta de Cores Custom
   =========================================== */

@theme inline {
  /* Paleta OKLCH */
  --color-red-100: oklch(0.83 0.11 20);
  --color-red-200: oklch(0.72 0.18 20);
  --color-red-300: oklch(0.66 0.16 20);
  --color-red-400: oklch(0.51 0.13 20);
  
  --color-orange-100: oklch(0.82 0.11 70);
  --color-orange-200: oklch(0.71 0.18 70);
  --color-orange-300: oklch(0.65 0.16 70);
  --color-orange-400: oklch(0.5 0.13 70);
  
  --color-lime-100: oklch(0.81 0.11 140);
  --color-lime-200: oklch(0.69 0.18 140);
  --color-lime-300: oklch(0.63 0.16 140);
  --color-lime-400: oklch(0.49 0.13 140);
  
  --color-violet-100: oklch(0.83 0.11 300);
  --color-violet-200: oklch(0.72 0.18 300);
  --color-violet-300: oklch(0.66 0.16 300);
  --color-violet-400: oklch(0.51 0.13 300);
  
  --color-brand-100: oklch(0.8 0.11 155);
  --color-brand-200: oklch(0.68 0.18 155);
  --color-brand-300: oklch(0.63 0.16 155);
  --color-brand-400: oklch(0.48 0.13 155);
  
  /* RubyUI Theme Variables */
  --color-background: oklch(100% 0 0);
  --color-foreground: oklch(15% 0 0);
  --color-primary: oklch(0.63 0.16 155);
  --color-primary-foreground: oklch(100% 0 0);
  --color-secondary: oklch(95% 0 0);
  --color-secondary-foreground: oklch(20% 0 0);
  --color-destructive: oklch(0.66 0.16 20);
  --color-destructive-foreground: oklch(100% 0 0);
  --color-muted: oklch(95% 0 0);
  --color-muted-foreground: oklch(45% 0 0);
  --color-accent: oklch(0.72 0.18 300);
  --color-accent-foreground: oklch(100% 0 0);
  --color-warning: oklch(0.71 0.18 70);
  --color-warning-foreground: oklch(20% 0 0);
  --color-success: oklch(0.69 0.18 140);
  --color-success-foreground: oklch(100% 0 0);
  --color-card: oklch(100% 0 0);
  --color-card-foreground: oklch(15% 0 0);
  --color-popover: oklch(100% 0 0);
  --color-popover-foreground: oklch(15% 0 0);
  --color-border: oklch(90% 0 0);
  --color-input: oklch(90% 0 0);
  --color-ring: oklch(0.63 0.16 155);
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;
}

/* Dark mode */
@custom-variant dark (&:is(.dark *));

.dark {
  --color-background: oklch(15% 0 0);
  --color-foreground: oklch(95% 0 0);
  --color-primary: oklch(0.68 0.18 155);
  --color-primary-foreground: oklch(15% 0 0);
  --color-secondary: oklch(25% 0 0);
  --color-secondary-foreground: oklch(95% 0 0);
  --color-destructive: oklch(0.72 0.18 20);
  --color-destructive-foreground: oklch(15% 0 0);
  --color-muted: oklch(25% 0 0);
  --color-muted-foreground: oklch(65% 0 0);
  --color-accent: oklch(0.83 0.11 300);
  --color-accent-foreground: oklch(15% 0 0);
  --color-warning: oklch(0.82 0.11 70);
  --color-warning-foreground: oklch(15% 0 0);
  --color-success: oklch(0.81 0.11 140);
  --color-success-foreground: oklch(15% 0 0);
  --color-card: oklch(20% 0 0);
  --color-card-foreground: oklch(95% 0 0);
  --color-popover: oklch(20% 0 0);
  --color-popover-foreground: oklch(95% 0 0);
  --color-border: oklch(30% 0 0);
  --color-input: oklch(30% 0 0);
  --color-ring: oklch(0.68 0.18 155);
}
```

> [!WARNING]
> NÃO use `@tailwind base/components/utilities` - isso é sintaxe do v3!

---

## 2. Stimulus com Vite

### A. Instalar Pacotes

```bash
docker compose exec web bash

yarn add @hotwired/stimulus@^3.2 stimulus-vite-helpers@^3.1

exit
```

### B. [CRIAR/SOBRESCREVER] app/frontend/entrypoints/application.js

```javascript
import { Application } from "@hotwired/stimulus"
import { registerControllers } from "stimulus-vite-helpers"

// Start Stimulus
const application = Application.start()
window.Stimulus = application

// Auto-register controllers
const controllers = import.meta.glob("../controllers/**/*_controller.js", { eager: true })
registerControllers(application, controllers)

console.log("Stimulus iniciado!")
```

### C. [CRIAR] app/frontend/controllers/hello_controller.js

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["output"]
  static values = { name: String }
  
  connect() {
    console.log("Hello controller conectado!")
  }
  
  greet() {
    this.outputTarget.textContent = `Hello, ${this.nameValue}!`
  }
}
```

---

## 3. RubyUI

### A. Instalar Gems

```bash
docker compose exec web bash

bundle add ruby_ui --version "~> 1.0"
bundle add tailwind_merge --version "~> 0.13"

exit
```

### B. [CRIAR] config/initializers/ruby_ui.rb

```ruby
module RubyUI
  extend Phlex::Kit
end

Rails.autoloaders.main.inflector.inflect(
  "ruby_ui" => "RubyUI"
)

Rails.autoloaders.main.push_dir(
  "#{Rails.root}/app/components/ruby_ui", namespace: RubyUI
)

Rails.autoloaders.main.collapse(Rails.root.join("app/components/ruby_ui/*"))
```

### C. [CRIAR] app/components/ruby_ui/base.rb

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

### D. Gerar Componentes

```bash
docker compose exec web bash

rails g ruby_ui:component Card
rails g ruby_ui:component Button
rails g ruby_ui:component Badge
rails g ruby_ui:component Table
rails g ruby_ui:component Tabs

exit
```

### E. [MODIFICAR] app/views/base.rb

Adicionar `include RubyUI` após os outros includes:

```ruby
module Views
  class Base < Phlex::HTML
    include Phlex::Rails::Helpers::Routes
    include Phlex::Rails::Helpers::CSRFMetaTags
    include Phlex::Rails::Helpers::ContentFor
    include RubyUI  # <-- Adicionar esta linha
    
    # resto do código...
  end
end
```

### F. Corrigir Hover dos Componentes

> [!IMPORTANT]
> Substituir hover classes em `app/components/ruby_ui/button.rb`:

| Antes | Depois |
|-------|--------|
| `hover:bg-primary/90` | `hover:opacity-90` |
| `hover:bg-opacity-80` | `hover:opacity-80` |

---

## 4. Icons (Phlex Icons)

### A. Instalar Gem

```bash
docker compose exec web bash

bundle add phlex-icons --version "~> 2.0"

exit
```

### B. [CRIAR] config/initializers/phlex_icons.rb

```ruby
PhlexIcons.configure do |config|
  config.default_classes = 'size-6'
  config.default_pack = :hero
end

PhlexIcons::Hero.configure do |config|
  config.default_variant = :outline
end
```

### C. [MODIFICAR] app/views/base.rb

Adicionar `include PhlexIcons`:

```ruby
module Views
  class Base < Phlex::HTML
    include Phlex::Rails::Helpers::Routes
    include Phlex::Rails::Helpers::CSRFMetaTags
    include Phlex::Rails::Helpers::ContentFor
    include RubyUI
    include PhlexIcons  # <-- Adicionar esta linha
    
    # resto do código...
  end
end
```

---

## Verificação Obrigatória

```bash
docker compose exec web bin/dev
```

### Checklist

- [ ] Console mostra "Stimulus iniciado!"
- [ ] Classes Tailwind funcionam (ex: `bg-blue-500`)
- [ ] RubyUI components carregam sem erros

---

## Próximo Workflow

Após Frontend Stack pronto, executar: `@04-hotwire-morphing`