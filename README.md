# 📝 Posting Page - Projeto JavaScript

## 📌 Sobre o projeto

O **Posting Page** é uma aplicação web desenvolvida com **HTML, CSS e JavaScript**, simulando uma página de criação de publicações semelhante a redes sociais como Facebook e LinkedIn.

O usuário pode inserir um **título** e um **conteúdo**, enviar a publicação e visualizar o retorno dos dados através de uma comunicação com uma API externa.

Este projeto foi desenvolvido como prática de desenvolvimento Front-end, trabalhando conceitos fundamentais como:

* Manipulação do DOM
* Eventos JavaScript
* Formulários HTML
* Requisições HTTP com Fetch API
* Consumo de API REST
* Renderização dinâmica de dados

---

## 🚀 Funcionalidades

✅ Criar uma publicação através de formulário
✅ Inserir título e conteúdo do post
✅ Enviar dados utilizando método POST
✅ Consumir uma API externa
✅ Renderizar o retorno da API na página
✅ Limpar os campos após o envio

---

## 🛠️ Tecnologias utilizadas

* HTML5
* CSS3
* JavaScript ES6+
* Fetch API
* JSONPlaceholder API

---

## 📂 Estrutura do projeto

```
posting--page
│
├── index.html
├── style.css
├── main.js
└── README.md
```

---

## 🔗 API utilizada

Este projeto utiliza a API pública:

```
https://jsonplaceholder.typicode.com/posts
```

A requisição realizada utiliza:

### Método:

```
POST
```

### Corpo enviado:

```javascript
{
    title: "Título do post",
    body: "Conteúdo do post",
    userId: 1
}
```

---

## 💻 Como executar o projeto

### 1 - Clone o repositório

```bash
git clone https://github.com/seuusuario/posting--page.git
```

### 2 - Acesse a pasta

```bash
cd posting--page
```

### 3 - Abra o arquivo:

```
index.html
```

ou utilize a extensão **Live Server** no Visual Studio Code.

---

## 📸 Demonstração

A aplicação permite criar uma publicação:

```
Título:
Meu primeiro projeto JavaScript

Conteúdo:
Estou aprendendo desenvolvimento Web!
```

Após o envio, a publicação é renderizada automaticamente na tela.

---

## 👨‍💻 Autor

**Augusto Félix**

Desenvolvimento Web - 2026

---

## 📚 Aprendizados

Durante o desenvolvimento deste projeto foram praticados:

* Estruturação de páginas com HTML semântico
* Estilização com CSS
* Seleção de elementos com `querySelector`
* Eventos com `addEventListener`
* Prevenção do comportamento padrão do formulário com `preventDefault()`
* Envio de dados usando `fetch()`
* Tratamento de respostas utilizando Promises

---

⭐ Projeto desenvolvido para estudos em Desenvolvimento Web Front-end.
