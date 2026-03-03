# 🐳 Learning Docker com Node.js + Express

Projeto de estudo para aprender Docker com Node.js. Serve como referência pessoal.

---

## 📁 Estrutura do projeto

```
daleComDocker/
├── index.js
├── Dockerfile
├── docker-compose.yml
├── package.json
├── .dockerignore
└── .gitignore
```

---

## 📄 Arquivos

### `index.js`
Servidor Express simples.

```js
const express = require('express');

const PORT = 3000;
const HOST = '0.0.0.0';

const app = express();

app.get('/', (req, res) => {
    res.send('Hello World');
});

app.listen(PORT, HOST);
```

---

### `Dockerfile`
Define como a imagem Docker é construída. Usada em produção (sem nodemon, sem volume).

```dockerfile
FROM node:alpine

WORKDIR /usr/app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

> `CMD ["npm", "start"]` → roda `node index.js` (sem hot reload)

---

### `docker-compose.yml`
Configura como o container sobe no ambiente de **desenvolvimento**.

```yaml
services:
  app:
    build: .
    command: npm run dev
    ports:
      - "3000:3000"
    volumes:
      - .:/usr/app
      - /usr/app/node_modules
```

> O `command: npm run dev` **sobrescreve** o CMD do Dockerfile e usa nodemon.  
> O volume `.:/usr/app` espelha seu código local dentro do container em tempo real.

---

### `package.json`

```json
{
  "scripts": {
    "dev": "nodemon index.js",
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^5.2.1"
  },
  "devDependencies": {
    "nodemon": "^3.1.14"
  }
}
```

| Script | Comando | Uso |
|---|---|---|
| `npm run dev` | nodemon index.js | Desenvolvimento (hot reload) |
| `npm start` | node index.js | Produção (sem hot reload) |

---

### `.dockerignore`
O que **não** entra na imagem Docker.

```
node_modules
.git
```

### `.gitignore`
O que **não** vai pro GitHub.

```
node_modules
.env
```

---

## 🚀 Como usar

### Desenvolvimento com Docker (hot reload)
```bash
docker compose up
```
Altera o código → nodemon detecta → reinicia sozinho.

### Desenvolvimento sem Docker
```bash
npm run dev
```
Roda o Node direto na máquina. Mais rápido para projetos simples.

### Produção
```bash
docker compose up -d
```
O `-d` roda em background. Sem volume, sem nodemon — código travado dentro da imagem.

---

## 🧠 Conceitos importantes

### Dockerfile vs docker-compose
| | Dockerfile | docker-compose |
|---|---|---|
| O que é | Define a imagem | Define como rodar o container |
| Analogia | Receita do bolo | Forno + temperatura |

### Dev vs Produção
| | Dev | Prod |
|---|---|---|
| Comando | `npm run dev` | `npm start` |
| nodemon | ✅ | ❌ |
| Volume | ✅ (código ao vivo) | ❌ (código na imagem) |
| docker-compose | `command: npm run dev` | sem `command` |

### Prioridade de comando
1. `command` no docker-compose ← tem prioridade
2. `CMD` no Dockerfile ← padrão se não houver command

### Erros comuns
- **Porta já em uso** → `docker stop <id>` e `docker rm <id>`
- **código 143** → container recebeu SIGTERM (você apertou Ctrl+C ou não usou `-d`)
- **`version` obsoleto** → remover `version: "3"` do compose, não é mais necessário

---

## 📦 Comandos úteis

```bash
# Subir container em background
docker compose up -d

# Ver containers rodando
docker ps

# Parar container
docker stop <id>

# Remover container
docker rm <id>

# Rebuildar imagem (quando mudar Dockerfile ou dependências)
docker compose up --build

# Ver logs
docker logs <id>
```

> **Rebuildar só é necessário quando mudar o Dockerfile ou instalar novas dependências.**  
> Para mudanças no código, o volume cuida disso automaticamente.
