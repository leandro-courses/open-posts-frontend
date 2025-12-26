# 🌐 Open Posts - Frontend

Frontend do projeto **Open Posts**, desenvolvido em **React** com **Vite**.
Este aplicativo consome a API do backend (*Node.js + Express*) para exibir, criar e visualizar postagens, demonstrando os conceitos fundamentais do React: **componentes, props, estado, roteamento e efeitos colaterais**.

---

## 🚀 Tecnologias utilizadas

- ⚛️ **React 19**
- 🌐 **React Router DOM 7**
- ⚙️ **Vite** — ambiente de build e servidor de desenvolvimento
- 🎨 **React Icons** — ícones modernos para a interface
- 🧩 **ESLint** — padronização e boas práticas de código

---

## 📁 Estrutura do projeto

```plaintext
open-posts-frontend/
│
├── index.html               # HTML principal
├── vite.config.js           # Configuração do Vite
├── package.json             # Scripts e dependências do projeto
│
├── src/
│   ├── main.jsx             # Ponto de entrada da aplicação
│   ├── index.css            # Estilos globais
│   │
│   ├── components/          # Componentes reutilizáveis
│   │   ├── MainHeader.jsx
│   │   ├── Modal.jsx
│   │   ├── Post.jsx
│   │   └── PostsList.jsx
│   │
│   └── routes/              # Páginas e rotas da aplicação
│       ├── RootLayout.jsx
│       ├── Posts.jsx
│       ├── PostDetails.jsx
│       └── NewPost.jsx
````

---

## ⚙️ Instalação e execução

1. **Clonar o repositório:**

```bash
git clone https://github.com/leandro-courses/open-posts-frontend.git
cd open-posts-frontend
```

2. **Instalar as dependências:**

```bash
npm install
```

3. **Executar o servidor de desenvolvimento:**

```bash
npm run dev
```

4. Acesse o app em:

```bash
http://localhost:5173
```

---

## 🔗 Integração com o backend

Este frontend consome a API do projeto [**Open Posts Backend**](https://github.com/leandro-courses/open-posts-backend).
Certifique-se de que o servidor Node.js esteja rodando localmente antes de iniciar o frontend.

**Por padrão, o backend deve estar disponível em:**

```bash
http://localhost:8080
```

O frontend faz requisições para as rotas:

* `GET /posts` → buscar todas as postagens
* `GET /posts/:id` → buscar detalhes de uma postagem
* `POST /posts` → criar uma nova postagem

---

## 🧭 Estrutura das rotas

| Caminho        | Componente    | Descrição                                 |
| -------------- | ------------- | ----------------------------------------- |
| `/`            | `Posts`       | Lista todas as postagens                  |
| `/create-post` | `NewPost`     | Formulário para criar nova postagem       |
| `/:postId`     | `PostDetails` | Exibe detalhes de uma postagem específica |

---

## 🧠 Conceitos explorados

* Componentização e reutilização de UI
* Roteamento com `react-router-dom`
* Manipulação de formulários com *actions*
* Uso de *loaders* para buscar dados de forma assíncrona
* Comunicação entre front-end e back-end REST
* CSS Modules para escopo de estilos

---

## 📦 Scripts disponíveis

| Script            | Função                               |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Inicia o servidor de desenvolvimento |
| `npm run build`   | Gera o build de produção             |
| `npm run preview` | Executa o build localmente           |
| `npm run lint`    | Verifica problemas de linting        |

---

## 💡 Observação

* Caso deseje alterar o endereço do backend, edite os `fetch()` nos arquivos de rota (`Posts.jsx`, `NewPost.jsx`, `PostDetails.jsx`).
* Certifique-se de que o backend esteja ativo **antes** de usar o app, para evitar erros de conexão.

---

👨‍💻 **Autor:** *Leandro Medvedev*
