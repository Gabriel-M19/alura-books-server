# 📚 Alura Books — Server API

API REST desenvolvida com **Node.js** e **Express** para gerenciamento de livros e favoritos, seguindo o padrão de arquitetura **MVC** (Model-View-Controller).

> Projeto back-end desenvolvido como parte dos estudos em Node.js, Express e desenvolvimento full stack com React.

---

## 🚀 Tecnologias Utilizadas

| Tecnologia | Versão | Finalidade |
|---|---|---|
| Node.js | — | Runtime JavaScript |
| Express | 4.18.2 | Framework web e roteamento |
| Nodemon | 2.0.20 | Reinicialização automática em dev |

---

## ✅ Funcionalidades

- Listagem de todos os livros disponíveis
- Busca de livros por categoria
- Adição e remoção de livros favoritos
- API REST consumida pelo front-end em React

---

## 📁 Estrutura do Projeto

```
alura-books-server/
├── controladores/      # Lógica de negócio (Controllers)
├── rotas/              # Definição dos endpoints (Routes)
├── servicos/           # Acesso e manipulação de dados (Services)
├── livros.json         # Base de dados de livros
├── favoritos.json      # Base de dados de favoritos
└── app.js              # Configuração e inicialização do servidor
```

---

## 🔌 Endpoints da API

| Método | Rota | Descrição |
|---|---|---|
| GET | `/livros` | Retorna todos os livros |
| GET | `/livros/:categoria` | Retorna livros por categoria |
| GET | `/favoritos` | Retorna os livros favoritos |
| POST | `/favoritos` | Adiciona um livro aos favoritos |
| DELETE | `/favoritos/:id` | Remove um livro dos favoritos |

---

## ⚙️ Como Executar

### Pré-requisitos

- Node.js 18+
- npm

### Instalação e execução

```bash
# Clone o repositório
git clone https://github.com/Gabriel-M19/alura-books-server.git

# Entre na pasta
cd alura-books-server

# Instale as dependências
npm install

# Inicie o servidor
npm start
```

A API estará disponível em `http://localhost:3000`

---

## 🏗️ Arquitetura

O projeto segue o padrão **MVC** aplicado a APIs REST:

- **Rotas** — definem os endpoints e direcionam as requisições
- **Controladores** — recebem as requisições e orquestram a resposta
- **Serviços** — acessam e manipulam os dados (livros.json / favoritos.json)

---

## 🔗 Front-end

Este servidor foi desenvolvido para ser consumido pelo front-end **Alura Books**, desenvolvido em React.

---

## 👨‍💻 Autor

**Gabriel de Melo Rodrigues**
- GitHub: [@Gabriel-M19](https://github.com/Gabriel-M19)
- LinkedIn: [gabriel-melo-6780ab261](https://www.linkedin.com/in/gabriel-melo-6780ab261)