# ✍️ DevBlog — Plataforma de Artigos com Laravel 13, Livewire 4 & Flux UI

Plataforma web moderna de blog e publicações técnicas (**DevBlog**) voltada para o compartilhamento de artigos, tutoriais e boas práticas da comunidade **PHP & Laravel**.

Desenvolvida com **Laravel 13**, componentes single-file do **Livewire 4** (`pages::`) e a biblioteca oficial de interface **Livewire Flux UI**, a aplicação entrega navegação fluida estilo SPA (`wire:navigate`), suporte completo a *Dark Mode* e um estúdio interativo de criação de artigos com pré-visualização em tempo real.

---

## ✨ Funcionalidades Principais

### 📰 Feed Editorial & Leitura (`pages::home`)
- **Hero Section & Destaque da Semana:** Apresentação automática do artigo publicado mais recente em layout de destaque (*Featured Post*), acompanhado de grade responsiva para as demais publicações (`Últimas Publicações`).
- **Metadados Inteligentes:** Cálculo automático do tempo estimado de leitura (~200 palavras por minuto), exibição de *badges* de tags, data formatada e avatar dinâmico do autor.
- **Listagem Filtrada por Status:** Apenas artigos com status `publicado` são exibidos no feed público, utilizando *Eager Loading* do autor (`Postagem::with('user')`).

### 🎨 Estúdio de Criação de Publicações (`pages::create-post`)
- **Editor Estruturado em Duas Colunas:**
  - Campo de título e editor de conteúdo com contagem de palavras em tempo real.
  - Configurações laterais de status (`publicado` visível no feed ou `rascunho` privado) e seleção de categoria técnica (*Laravel*, *PHP Moderno*, *Livewire & Flux*, *Tailwind CSS*, *Banco de Dados & Eloquent*, *DevOps & Deploy*, *Dicas & Boas Práticas*).
- **Preview Reativo de Capa & Tags:** Pré-visualização imediata da imagem de capa informada via URL (com fallback automático para imagem padrão) e parser dinâmico de tags separadas por vírgula (`#tags`).
- **Modal de Pré-visualização (`flux:modal`):** Permite inspecionar exatamente como o artigo será renderizado para os leitores antes de publicar ou salvar como rascunho.

### 🔐 Autenticação & Navegação SPA
- **Cadastro e Login Reativos (`pages::register` e `pages::login`):** Validações em português em tempo real, visualização de senha nos inputs Flux, opção *"Lembrar-me"*, aceite de termos e encerramento seguro de sessão (`LogoutController`).
- **Experiência Single-Page Application:** Transições instantâneas entre páginas sem recarregamento completo do navegador utilizando `Route::livewire()` e `wire:navigate`.
- **Modelagem com Soft Deletes:** Estrutura de banco preparada para usuários (`users`), artigos (`postagens` com coluna `tags` em JSON e enum `rascunho`/`publicado`) e comentários (`comentarios`), ambos com exclusão lógica (`SoftDeletes`) e chaves estrangeiras em cascata.

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologias e Versões |
| :--- | :--- |
| **Linguagem** | PHP `^8.3` |
| **Framework Backend** | Laravel Framework `^13.8` |
| **Full-Stack Reativo** | Livewire `^4.3` (Single-File Components `resources/views/pages/⚡*.blade.php`) |
| **Design System & UI** | Livewire Flux UI `^2.15` (`livewire/flux`) + Suporte Dark/Light Mode |
| **Estilização & Build** | Tailwind CSS `^4.0.0` (`@tailwindcss/vite ^4.0.0`) + Vite `^8.0.0` |
| **Banco de Dados** | SQLite (padrão) / MySQL via Eloquent ORM |
| **Testes & Qualidade** | PHPUnit `^12.5.12`, Laravel Pint `^1.27`, Laravel Pail `^1.2.5` |

---

## 📂 Estrutura do Projeto

```text
blog-livewire/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── Auth/
│   │           └── LogoutController.php  # Encerramento de sessão autenticada
│   ├── Models/
│   │   ├── User.php                      # Usuário autor com relacionamentos Eloquent
│   │   ├── Postagem.php                  # Artigos (cast JSON de tags, status e SoftDeletes)
│   │   └── Comentario.php                # Comentários vinculados às postagens (SoftDeletes)
│   └── Providers/
│       └── AppServiceProvider.php
├── database/
│   ├── migrations/
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 2026_07_04_023629_create_postagens_table.php
│   │   └── 2026_07_04_023632_create_comentarios_table.php
│   └── seeders/
│       └── DatabaseSeeder.php            # Cria usuário inicial de teste
├── resources/
│   └── views/
│       ├── components/
│       │   └── nav.blade.php             # Barra de navegação superior construída com Flux UI
│       ├── layouts/                      # Layout base da aplicação
│       └── pages/                        # Componentes Single-File do Livewire 4
│           ├── ⚡home.blade.php          # Feed principal, destaque da semana e grid de posts
│           ├── ⚡create-post.blade.php   # Estúdio de criação de artigos e modal de preview
│           ├── ⚡login.blade.php         # Tela de login com validação reativa
│           └── ⚡register.blade.php      # Tela de cadastro de novos autores
├── routes/
│   └── web.php                           # Definição das rotas Route::livewire(...) e logout
├── composer.json
└── package.json
```

---

## 🚀 Instalação e Execução Local

### Pré-requisitos
- **PHP 8.3+** (com extensão `pdo_sqlite` ou driver do seu SGBD habilitado)
- **Composer**
- **Node.js & NPM**

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/felipecarvalho-back/blog-livewire.git
   cd blog-livewire
   ```

2. **Execute o script automatizado de setup:**
   *(Instala pacotes Composer e NPM, cria o `.env`, gera a `APP_KEY`, executa as migrations e compila os assets do Vite)*
   ```bash
   composer setup
   ```
   > Caso utilize SQLite e o arquivo ainda não exista, crie-o antes da migração com `touch database/database.sqlite` (Linux/macOS) ou `New-Item database/database.sqlite` (PowerShell) e rode `php artisan migrate --seed`.

3. **Inicie o ambiente de desenvolvimento:**
   *(Sobe o servidor PHP, worker de filas e Vite HMR em paralelo)*
   ```bash
   composer dev
   ```

4. Acesse no navegador: `http://localhost:8000`

---

## 🧪 Executando os Testes

Para rodar os testes automatizados com **PHPUnit 12**:

```bash
composer test
```

---

## 👨‍💻 Autor

Desenvolvido por **Felipe Oropeza** — [@felipecarvalho-back](https://github.com/felipecarvalho-back)
