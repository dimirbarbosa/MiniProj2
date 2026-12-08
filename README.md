# Animalec com Docker

Ambiente Docker para correr o projeto **Animalec** (Portela & Queirós, 2020, *Desenvolvimento Avançado para a Web*, FCA) sem instalar Node, Vue CLI nem MongoDB na máquina. Segue a configuração do enunciado da Tarefa 3.2: API na porta 8080, *front-end* na 8081, base de dados `test` e utilizador `admin` / `admin`.

Este repositório só tem o ambiente. O código do Animalec não está incluído.

## 1. Colocar o código do Animalec

Copiar as duas pastas do projeto do livro para dentro desta pasta, com estes nomes:

```
animalec-docker/
├── backend/            ← pasta do back-end (tem app.js e package.json; no código partilhado no fórum chama-se fca_webbook2-master)
├── frontend/           ← pasta do front-end (tem src/ e package.json; no código partilhado no fórum chama-se Front-end_Animalec-master)
├── docker/
└── docker-compose.yml
```

## 2. Alterar duas linhas no código

Para o código ler a configuração do Docker (os valores originais ficam como alternativa):

**`backend/config/config.js`**, na linha do `uri`:

```js
uri: process.env.MONGODB_URI || 'mongodb+srv://...valor original...',
```

**`frontend/src/api/config.js`**:

```js
const API_URL = process.env.VUE_APP_API_URL || "https://...valor original...";
```

## 3. Arrancar

```bash
chmod -R a+rX docker   # os contentores do curl e do MongoDB não correm como root
docker compose up
```

Na primeira vez demora alguns minutos (o `npm ci` corre dentro de cada contentor).

| Serviço | Endereço |
|---|---|
| *Front-end* (Vue 2) | http://localhost:8081 |
| *Back-end* (API Express) | http://localhost:8080 |
| MongoDB 4.4 | mongodb://localhost:27017/test |

**Utilizadores de teste** (criados pelo serviço `seed`, através da API):

- `admin` / `admin`: administrador, vê a entrada ADMIN no menu (*back-office*)
- `aluno` / `aluno123`: utilizador normal

**Dados iniciais** (inseridos só quando a base de dados é criada):

- `docker/mongo-init/01-animais.js`: os 4 animais de `frontend/db/db.json`. As fotografias do cão e do gato originais já não existem e foram trocadas por imagens do Wikimedia Commons;
- `docker/mongo-init/02-quizzes.js`: 6 questões, 2 quizzes e os 5 níveis de utilizador, no lugar das coleções `questions`, `quizzes` e `user_levels` que o enunciado manda copiar da base de dados do livro (no MongoDB Atlas).

## Comandos úteis

- Parar: `docker compose down`
- Recomeçar com a base de dados vazia: `docker compose down -v` (apaga também os `node_modules` dos contentores)
- Ver os registos do *back-end*: `docker compose logs -f backend`
- Os dois servidores estão em modo de desenvolvimento: o *front-end* recarrega no *browser* e a API reinicia sozinha (com o nodemon) quando o código muda.
