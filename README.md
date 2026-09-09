# SAF - Sistema de Avaliação de Filmes 🎬

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![JWT](https://img.shields.io/badge/JWT-Authentication-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

Projeto desenvolvido para a disciplina de Programação para a Internet I, com o objetivo de criar uma aplicação web para avaliação e descoberta de filmes. O sistema permite que usuários consultem filmes, visualizem detalhes, naveguem por categorias, realizem buscas, avaliem títulos e gerenciem suas contas no site.

A aplicação integra um frontend estático a uma API REST, responsável pela autenticação, processamento das requisições e persistência dos dados.

---

## 📌 Sobre o Projeto

O SAF é uma aplicação web de avaliação de filmes que reúne funcionalidades comuns de plataformas de recomendação e interação do usuário. O objetivo principal foi aplicar conceitos de desenvolvimento web full-stack em um projeto funcional, com foco em organização do código, comunicação entre frontend e backend e uso de banco de dados local.

Entre as principais funcionalidades do projeto estão:

- listagem de filmes em destaque;
- consulta por categoria;
- busca por título;
- página de detalhes do filme;
- sistema de avaliações com nota e comentário;
- cadastro e login de usuários;
- atualização de nome e senha;
- visualização das avaliações do usuário;
- ranking dos filmes com melhor avaliação.

---

## ✨ Diferenciais

- API REST desenvolvida com Node.js e Express;
- Banco de dados SQLite para armazenamento local;
- Autenticação com JWT;
- Criptografia de senhas com bcryptjs;
- Frontend em HTML, CSS e JavaScript puro;
- Estrutura organizada por rotas, controllers e banco de dados;

---

## 📷 Demonstração

A seguir, algumas das telas mais representativas do projeto e dos principais fluxos de uso:

### Página inicial

<p align="center">
  <img src="docs/screenshots/home.png" alt="Página inicial do SAF" width="900"/>
</p>

### Login e cadastro

<p align="center">
  <img src="docs/screenshots/login.png" alt="Tela de login do SAF" width="430"/>
  <img src="docs/screenshots/cadastro.png" alt="Tela de cadastro do SAF" width="430"/>
</p>

### Página do Usuário

<p align="center">
  <img src="docs/screenshots/usuario.png" alt="Página do usuário do SAF" width="900"/>
</p>

### Categorias e navegação por gênero

<p align="center">
  <img src="docs/screenshots/categorias.png" alt="Página de categorias do SAF" width="900"/>
</p>

<p align="center">
  <img src="docs/screenshots/categoria.png" alt="Página de categoria específica do SAF" width="900"/>
</p>

### Ranking e busca por filmes

<p align="center">
  <img src="docs/screenshots/ranking.png" alt="Página de ranking do SAF" width="900"/>
</p>

<p align="center">
  <img src="docs/screenshots/busca-1.png" alt="Busca por filme no SAF" width="900"/>
</p>

### Página de um Filme

<p align="center">
  <img src="docs/screenshots/filme.png" alt="Página de Filme" width="900"/>
</p>

> As demais capturas também estão disponíveis na pasta `docs/screenshots` do repositório.

---

## 🛠️ Tecnologias Utilizadas

- Node.js
- Express.js
- SQLite
- JavaScript ES6+
- JWT
- bcryptjs
- HTML5
- CSS3

---

## 🏗️ Arquitetura do Projeto

A aplicação é organizada em módulos com responsabilidades separadas, facilitando a manutenção e a compreensão do código.

### Fluxo geral da aplicação

```text
Cliente (browser)
   ↓
Express server
   ↓
Routes → Controllers → Database
   ↓
Resposta JSON / páginas estáticas
```

---

## 📂 Estrutura do Projeto

```text
sistema-avaliacao-filmes/
│
├── controllers/
│   ├── filmes.controllers.js
│   └── usuarios.controllers.js
│
├── database/
│   ├── db.js
│   ├── tables.js
│   ├── seed.avaliacoes.js
│   ├── seed.filmes.js
│   ├── seed.generos.js
│   └── seed.usuarios.js
│
├── public/
│   ├── css/
│   ├── img/
│   ├── js/
│   ├── *.html
│   └── ...
│
├── routes/
│   ├── filmes.routes.js
│   └── usuarios.routes.js
│
├── index.js
├── package.json
├── package-lock.json
├── README.md
└── .gitignore
```

---

## ⚙️ Como Executar o Projeto

### Pré-requisitos

- Node.js instalado
- npm instalado
- Git instalado

### 1. Clone o repositório e acesse a pasta

```bash
git clone https://github.com/jalmirsiqueira3/sistema-avaliacao-filmes.git

cd sistema-avaliacao-filmes
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure o banco de dados

```bash
npm run db:setup
npm run db:seed
```

### 4. Inicie o servidor

```bash
npm start
```

### 5. Acesse a aplicação

Abra no navegador:

```text
http://localhost:55555
```

---

## 🔌 Endpoints Principais

A API do projeto expõe diversas rotas para consumo via frontend ou testes manuais.

### Filmes

- `GET /api/filmes/lancamentos` — retorna os filmes mais recentes
- `GET /api/filmes/ranking` — retorna o ranking dos filmes
- `GET /api/filmes/categoria/:categoria` — lista filmes por categoria
- `GET /api/filmes/busca/:titulo` — busca filmes por nome
- `GET /api/filme/:id` — retorna os detalhes de um filme
- `GET /api/filme/comentarios/:id` — retorna comentários e avaliações de um filme
- `POST /api/filme/avalia` — realiza avaliação de um filme

### Usuários

- `POST /api/usuario/logar` — autentica usuário
- `POST /api/usuario/adicionar` — cadastra novo usuário
- `PATCH /api/usuario/atualizar/nome` — atualiza nome do usuário
- `PATCH /api/usuario/atualizar/senha` — atualiza senha do usuário
- `DELETE /api/usuario/delete` — remove usuário
- `GET /api/usuario/avaliacoes/:id` — retorna avaliações de um usuário

---

## 🧪 Observações Importantes

- O projeto utiliza a porta `55555` para execução local.
- O comando `npm test` está configurado apenas como placeholder no arquivo `package.json`, então a execução da aplicação deve ser feita com `npm start`.
- O banco de dados é local e armazenado em `database/banco.db`.

---

## 📈 Habilidades Demonstradas

Este projeto é uma boa demonstração de habilidades práticas em:

- desenvolvimento de APIs REST com Node.js e Express;
- integração entre frontend e backend;
- uso de banco de dados relacional local;
- modelagem e persistência de dados com SQLite;
- autenticação e armazenamento seguro de senhas utilizando JWT e bcryptjs;
- organização de aplicações em módulos;
- construção de aplicações web do zero;
- desenvolvimento de funcionalidades de CRUD.

---

## 👨‍💻 Autores

### Jalmir Siqueira
- [GitHub](https://github.com/jalmirsiqueira3)
- [LinkedIn](https://www.linkedin.com/in/jalmir-siqueira-a3221828a)

### Joelmir Siqueira
- [GitHub](https://github.com/joelmirsiqueira)
- [LinkedIn](https://www.linkedin.com/in/joelmirsilva-de-siqueira-815a81332)