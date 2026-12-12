# 🍽️ Restaurant API

API REST para gerenciamento de cardápio de restaurantes, desenvolvida com Node.js puro, utilizando o módulo nativo `node:http`, sem frameworks como Express.

O projeto foi desenvolvido com foco no aprendizado de desenvolvimento backend, organização em camadas, validação de dados, tratamento de erros e operações CRUD.

## 🚀 Tecnologias utilizadas

- **Node.js** — ambiente de execução JavaScript.
- **node:http** — criação do servidor HTTP.
- **JavaScript (ES Modules)** — organização e modularização do código.
- **Node.js File System (`fs/promises`)** — persistência dos dados em arquivo JSON.
- **Postman** — testes dos endpoints.

## ⚙️ Funcionalidades

- Cadastrar pratos.
- Listar todos os pratos.
- Buscar um prato pelo ID.
- Buscar pratos por categoria.
- Atualizar informações de um prato.
- Excluir pratos.
- Validar dados recebidos.
- Impedir cadastro de pratos duplicados.
- Tratar erros com códigos HTTP apropriados.
- Persistir informações em arquivo JSON.

## 📁 Estrutura do projeto

```text
restaurant-api/
│
├── src/
│   ├── models/
│   │   └── dish.js
│   │
│   ├── services/
│   │   ├── dish-service.js
│   │   └── storage-service.js
│   │
│   ├── controllers/
│   │   └── dish-controller.js
│   │
│   ├── routes/
│   │   └── dish-routes.js
│   │
│   ├── middlewares/
│   │   ├── validator.js
│   │   └── error-handler.js
│   │
│   ├── utils/
│   │   ├── response-helper.js
│   │   └── router.js
│   │
│   └── server.js
│
├── data.json
├── package.json
└── README.md
```

## 🔧 Instalação e execução

**1. Clone o repositório**

```bash
git clone https://github.com/Mattycrv/restaurant-api.git
```

**2. Entre na pasta do projeto**

```bash
cd restaurant-api
```

**3. Instale as dependências**

```bash
npm install
```

**4. Inicie o servidor**

```bash
node src/server.js
```

O servidor estará disponível em:

```text
http://localhost:3000
```

## 📌 Endpoints

Base URL: `http://localhost:3000`

| Método | Endpoint                 | Descrição                  |
| ------ | ------------------------ | -------------------------- |
| GET    | `/pratos`                | Lista todos os pratos      |
| GET    | `/pratos/:id`            | Busca um prato pelo ID     |
| GET    | `/pratos/categoria/:cat` | Lista pratos por categoria |
| POST   | `/pratos`                | Cadastra um novo prato     |
| PUT    | `/pratos/:id`            | Atualiza um prato          |
| DELETE | `/pratos/:id`            | Exclui um prato            |

### 1. Listar todos os pratos

**GET** `/pratos`

Retorna todos os pratos cadastrados.

Exemplo de resposta:

```json
[
  {
    "id": "uuid-do-prato",
    "name": "Pizza",
    "price": 35,
    "category": "Massas"
  }
]
```

### 2. Buscar prato por ID

**GET** `/pratos/:id`

Retorna um prato específico utilizando seu identificador.

Exemplo:

```text
GET /pratos/uuid-do-prato
```

### 3. Buscar pratos por categoria

**GET** `/pratos/categoria/:cat`

Retorna todos os pratos pertencentes à categoria informada.

Exemplo:

```text
GET /pratos/categoria/Massas
```

### 4. Cadastrar prato

**POST** `/pratos`

Recebe os dados de um novo prato no formato JSON.

Exemplo de requisição:

```json
{
  "name": "Hambúrguer",
  "price": 28.9,
  "category": "Lanches"
}
```

Exemplo de resposta:

```json
{
  "id": "uuid-gerado-automaticamente",
  "name": "Hambúrguer",
  "price": 28.9,
  "category": "Lanches"
}
```

Status de sucesso: `201 Created`.

### 5. Atualizar prato

**PUT** `/pratos/:id`

Atualiza os dados de um prato existente.

O endpoint exige o envio dos três campos: `name`, `price` e `category`.

Exemplo de requisição:

```json
{
  "name": "Hambúrguer Artesanal",
  "price": 35,
  "category": "Lanches"
}
```

Status de sucesso: `200 OK`.

### 6. Excluir prato

**DELETE** `/pratos/:id`

Remove um prato utilizando seu ID.

Exemplo:

```text
DELETE /pratos/uuid-do-prato
```

Exemplo de resposta:

```json
{
  "message": "Prato excluído com sucesso."
}
```

Status de sucesso: `200 OK`.

## 🛡️ Validações e tratamento de erros

A API possui validações para garantir a integridade dos dados recebidos.

Regras implementadas:

- Nome obrigatório e do tipo string.
- Preço numérico, finito e maior que zero.
- Categoria obrigatória e do tipo string.
- Rejeição de propriedades não permitidas.
- Prevenção de pratos duplicados, considerando nome e categoria.
- Comparação de nomes e categorias sem distinção entre letras maiúsculas e minúsculas.
- Verificação da existência do prato antes de atualizá-lo ou excluí-lo.

### Códigos HTTP utilizados

| Código | Descrição                          |
| ------ | ---------------------------------- |
| 200    | Requisição executada com sucesso   |
| 201    | Recurso criado com sucesso         |
| 400    | Dados inválidos ou prato duplicado |
| 404    | Prato ou rota não encontrada       |
| 500    | Erro interno do servidor           |

## 🏗️ Arquitetura

O projeto utiliza uma arquitetura organizada em camadas, separando responsabilidades:

- **Models:** criação e estruturação dos objetos de prato.
- **Services:** implementação das regras de negócio e operações com os dados.
- **Controllers:** processamento das requisições e envio das respostas HTTP.
- **Routes:** definição dos endpoints e direcionamento das requisições.
- **Middlewares:** validação de dados e tratamento de erros.
- **Utils:** funções auxiliares reutilizáveis.
- **Server:** inicialização do servidor HTTP.

## 💾 Persistência de dados

Os dados são armazenados localmente no arquivo `data.json`.

As operações de leitura e escrita são realizadas de forma assíncrona utilizando `node:fs/promises`.

Os identificadores dos pratos são gerados automaticamente com `randomUUID()`, disponibilizado pelo módulo nativo `node:crypto`.

## 🧪 Testes

Os endpoints foram testados utilizando Postman, verificando:

- Operações CRUD.
- Cadastro de dados inválidos.
- Tentativas de cadastro duplicado.
- Atualização de pratos.
- Tentativas de atualização com duplicidade.
- Busca de IDs inexistentes.
- Exclusão de pratos.

## 📚 Objetivo do projeto

Este projeto faz parte dos meus estudos em desenvolvimento backend com Node.js.

O principal objetivo foi compreender como construir uma API REST utilizando recursos nativos do Node.js, sem depender de frameworks, aplicando conceitos de arquitetura, modularização, operações assíncronas, validação e tratamento de erros.

---

**Desenvolvido como projeto de estudo em Backend Development com Node.js.**
