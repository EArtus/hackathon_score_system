# Sistema de avaliação para hackathon

Projeto web de gerenciamento de equipes, avaliadores e avaliações, com frontend e API REST separados. Projeto de estudo que demonstra arquitetura full stack.

## Tecnologias
Node.js, Express, TypeScript, PostgreSQL, JWT, Next.js e Tailwind CSS.

## Estrutura
- `backend/`: API, controladores, rotas e banco de dados.
- `frontend/my-app/`: interface web.

## Instalação local
```bash
git clone https://github.com/EArtus/hackathon_score_system.git
cd hackathon_score_system
cd backend
npm install
```
Copie `backend/.env.example` para `backend/.env` e preencha com credenciais de um banco PostgreSQL local exclusivo para testes. Use senha e segredo JWT novos, aleatórios e diferentes dos usados anteriormente. Não faça commit do arquivo .env. Configure o schema de banco conforme os modelos e rotas do projeto antes de iniciar o servidor (ver scripts em package.json).

Em outro terminal, a partir da raiz:
```bash
cd frontend/my-app
npm install
npm run dev
```
Confira as URLs da API e as portas de desenvolvimento nas configurações. Instalação, autenticação, CRUD e avaliações devem ser testados em ambiente isolado antes de uso real.

## Segurança e manutenção
A configuração local foi retirada da versão atual; arquivos antigos podem continuar no histórico. Dependências e artefatos gerados já rastreados precisam de limpeza adicional. Não utilize credenciais anteriores nem exponha o protótipo na internet sem revisão.


## Status
Projeto de estudo/portfólio, sem garantia de uso em produção. A execução ponta a ponta precisa ser validada no ambiente indicado. Use dados fictícios nos testes.
