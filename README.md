# 🏆 Sistema de Avaliação para Hackathon

Sistema web completo (frontend + backend) desenvolvido para gerenciar avaliações em eventos de Hackathon. Permite o cadastro de avaliadores e equipes, atribuição de notas e visualização dos resultados em tempo real.

---

## 📌 Funcionalidades

### 🔒 Backend (API REST)

- **Node.js + Express**: Servidor backend robusto e escalável.
- **PostgreSQL**: Banco de dados relacional para armazenar informações de usuários, avaliadores, equipes e notas.
- **Autenticação JWT**: Proteção de rotas com middleware de autenticação.
- **Rotas organizadas** para:
  - Cadastro e login de usuários
  - CRUD de avaliadores e equipes
  - Atribuição de avaliadores às equipes
  - Registro de avaliações

### 🎨 Frontend (Web App)

- **Next.js + TypeScript**: SPA moderna com rotas dinâmicas e tipagem forte.
- **Tailwind CSS**: Estilização rápida e responsiva.
- **Páginas incluídas:**
  - Login
  - Cadastro de Avaliadores
  - Cadastro de Equipes
  - Atribuição de Avaliadores
  - Atribuição de Notas
  - Listagem de Avaliações
  - Listagem de Avaliadores
  - Listagem de Equipes

---

## 🛠️ Tecnologias Utilizadas

- **Backend:** Node.js, Express, PostgreSQL, JWT, dotenv
- **Frontend:** Next.js, TypeScript, Tailwind CSS, Axios

---

## ⚙️ Como executar o projeto

### ✅ Pré-requisitos

- Node.js (versão LTS recomendada)
- PostgreSQL
- npm ou yarn

---

### 🚀 Backend

1. Acesse a pasta do backend:
```bash
cd backend
```

2. Instale as dependências:
```bash
npm install
```

3. Configure o arquivo `.env` com suas variáveis de ambiente:
```env
DB_HOST=localhost
DB_USER=seu_usuario
DB_PASS=sua_senha
DB_NAME=nome_do_banco
JWT_SECRET=sua_chave_secreta
```

4. Inicie o servidor:
```bash
npm start
```

---

### 💻 Frontend

1. Acesse a pasta do frontend:
```bash
cd frontend/my-app
```

2. Instale as dependências:
```bash
npm install
```

3. Inicie o servidor de desenvolvimento:
```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:3000`.

---

## 📁 Estrutura do Projeto

```bash
📦 Hackathon
├── backend/              # API REST com Express e PostgreSQL
│   ├── controllers/      # Lógica das rotas
│   ├── middleware/       # Autenticação JWT
│   ├── routes/           # Rotas da aplicação
│   ├── models/           # Modelos de dados
│   └── index.js          # Ponto de entrada do servidor
│
├── frontend/
│   └── my-app/           # Aplicação web com Next.js + Tailwind
│       ├── pages/        # Páginas do sistema
│       ├── components/   # Componentes reutilizáveis
│       └── styles/       # Estilizações
```
