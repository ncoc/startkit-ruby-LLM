---
description: Cria página demonstrativa mostrando todas as dependências funcionando
---

# Demo Page

> Interagir em português pt-br

## Pré-requisitos

- [ ] Todos os workflows anteriores completados (01-04)
- [ ] Verificação: Console mostra "Hotwire (Turbo + Stimulus) iniciado!"

---

## 1. Criar Controller

```bash
docker compose exec web bash

bin/rails g controller Demo index --skip-routes

exit
```

---

## 2. [MODIFICAR] config/routes.rb

Adicionar rotas:

```ruby
Rails.application.routes.draw do
  root "demo#index"
  get "demo", to: "demo#index"
end
```

---

## 3. [CRIAR] app/views/demo/index_view.rb

```ruby
# frozen_string_literal: true

module Views
  module Demo
    class IndexView < Views::Base
      def view_template
        div(class: "min-h-screen bg-gradient-to-br from-slate-900 to-slate-800 p-8") do
          div(class: "max-w-4xl mx-auto space-y-8") do
            render_header
            render_stack_cards
            render_stimulus_demo
            render_rubyui_demo
            render_icons_demo
          end
        end
      end

      private

      def render_header
        div(class: "text-center space-y-4") do
          h1(class: "text-4xl font-bold text-white") { "🚀 Hyper-Modern Rails" }
          p(class: "text-slate-400 text-lg") do
            "Rails 8 • Phlex • Vite • Tailwind v4 • Stimulus • RubyUI • Hotwire Morphing"
          end
        end
      end

      def render_stack_cards
        div(class: "grid grid-cols-2 md:grid-cols-4 gap-4") do
          stack_items.each do |item|
            render_stack_card(item)
          end
        end
      end

      def render_stack_card(item)
        div(class: "bg-white/10 backdrop-blur rounded-xl p-4 text-center hover:bg-white/20 transition") do
          div(class: "text-3xl mb-2") { item[:icon] }
          div(class: "text-white font-medium") { item[:name] }
          div(class: "text-slate-400 text-sm") { item[:version] }
        end
      end

      def stack_items
        [
          { icon: "💎", name: "Ruby", version: "3.3.6" },
          { icon: "🛤️", name: "Rails", version: "8.0" },
          { icon: "⚡", name: "Vite", version: "5.x" },
          { icon: "🎨", name: "Tailwind", version: "v4" },
          { icon: "🔧", name: "Stimulus", version: "3.x" },
          { icon: "🧱", name: "Phlex", version: "2.x" },
          { icon: "💜", name: "RubyUI", version: "1.x" },
          { icon: "🔄", name: "Turbo", version: "Morphing" }
        ]
      end

      def render_stimulus_demo
        div(class: "bg-white/10 backdrop-blur rounded-xl p-6") do
          h2(class: "text-xl font-bold text-white mb-4") { "⚡ Stimulus Demo" }
          
          div(data: { controller: "counter" }) do
            div(class: "flex items-center gap-4") do
              button(
                class: "bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg transition",
                data: { action: "counter#decrement" }
              ) { "-" }
              
              span(
                class: "text-3xl font-bold text-white min-w-[60px] text-center",
                data: { counter_target: "count" }
              ) { "0" }
              
              button(
                class: "bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg transition",
                data: { action: "counter#increment" }
              ) { "+" }
            end
          end
        end
      end

      def render_rubyui_demo
        div(class: "bg-white/10 backdrop-blur rounded-xl p-6") do
          h2(class: "text-xl font-bold text-white mb-4") { "💜 RubyUI Components" }
          
          div(class: "flex flex-wrap gap-3") do
            render RubyUI::Button.new(variant: :primary) { "Primary Button" }
            render RubyUI::Button.new(variant: :secondary) { "Secondary" }
            render RubyUI::Button.new(variant: :destructive) { "Destructive" }
            render RubyUI::Badge.new { "Badge" }
            render RubyUI::Badge.new(variant: :secondary) { "Secondary Badge" }
          end
        end
      end

      def render_icons_demo
        div(class: "bg-white/10 backdrop-blur rounded-xl p-6") do
          h2(class: "text-xl font-bold text-white mb-4") { "🎨 Icons (Heroicons + Lucide)" }
          
          div(class: "mb-6") do
            h3(class: "text-lg font-semibold text-white mb-3") { "Heroicons" }
            div(class: "flex flex-wrap gap-4") do
              icon_with_label("Home", Hero::Home(class: "size-6 text-brand-200"))
              icon_with_label("User", Hero::User(class: "size-6 text-brand-200"))
              icon_with_label("Cog", Hero::Cog6Tooth(variant: :solid, class: "size-6 text-brand-200"))
            end
          end
          
          div do
            h3(class: "text-lg font-semibold text-white mb-3") { "Lucide" }
            div(class: "flex flex-wrap gap-4") do
              icon_with_label("House", Lucide::House(class: "size-6 text-violet-200"))
              icon_with_label("User", Lucide::User(class: "size-6 text-violet-200"))
              icon_with_label("Settings", Lucide::Settings(class: "size-6 text-violet-200"))
            end
          end
        end
      end

      def icon_with_label(label, icon)
        div(class: "flex flex-col items-center gap-1") do
          render icon
          span(class: "text-xs text-slate-400") { label }
        end
      end
    end
  end
end
```

---

## 4. [CRIAR] app/frontend/controllers/counter_controller.js

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["count"]
  static values = { count: { type: Number, default: 0 } }

  connect() {
    console.log("Counter controller conectado!")
    this.render()
  }

  increment() {
    this.countValue++
    this.render()
  }

  decrement() {
    this.countValue--
    this.render()
  }

  render() {
    this.countTarget.textContent = this.countValue
  }
}
```

---

## 5. [MODIFICAR] app/controllers/demo_controller.rb

Substituir conteúdo por:

```ruby
class DemoController < ApplicationController
  def index
    render Views::Demo::IndexView.new
  end
end
```

---

## 6. Iniciar Servidor

```bash
docker compose exec web bin/dev
```

---

## Verificação Final

Acessar http://localhost:3000 e verificar:

### Checklist

- [ ] Página carrega sem erros
- [ ] Gradient background renderiza (Tailwind v4)
- [ ] Cards da stack aparecem com hover effects
- [ ] Contador Stimulus incrementa/decrementa
- [ ] Botões RubyUI renderizam com cores corretas
- [ ] Ícones Heroicons e Lucide aparecem
- [ ] Console sem erros de JS
- [ ] Hot reload funciona (editar CSS → mudança instantânea)

---

## 🎉 Stack Completa!

Se todos os checks passaram, o ambiente Hyper-Modern Rails está funcionando!
