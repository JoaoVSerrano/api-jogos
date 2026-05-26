# API REST de Jogos Digitais

Esta aplicação foi criada para gerenciar jogos digitais, seus gêneros e as plataformas em que cada jogo está disponível.

O projeto usa:

- `TypeScript`
- `Express`
- `Prisma`
- `SQLite`

## O que a API faz

Com ela, você consegue:

- cadastrar gêneros
- cadastrar plataformas
- cadastrar jogos
- relacionar jogos com uma ou mais plataformas
- listar os dados cadastrados

## Estrutura dos dados

O projeto trabalha com três entidades principais:

- `Genero`
- `Plataforma`
- `Jogo`

Relacionamentos:

- um gênero pode ter vários jogos
- um jogo pertence a um gênero
- um jogo pode estar em várias plataformas
- uma plataforma pode ter vários jogos

## Antes de começar

Você precisa ter instalado na máquina:

- `Node.js`
- `npm`

Se quiser testar as requisições pelos arquivos da pasta `http`, vale instalar também a extensão `REST Client` no VS Code.

## Como rodar o projeto

### 1. Entre na pasta do projeto

```bash
cd API-REST-Jogos-Digitais
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Crie o banco e aplique a migration

Se for a primeira vez rodando o projeto, execute:

```bash
npx prisma migrate dev
```

Se quiser resetar o banco e começar do zero:

```bash
npx prisma migrate reset
```

Quando o Prisma pedir confirmação no reset, responda com `y`.

### 4. Inicie a API

```bash
npm run dev
```

Por padrão, o servidor sobe em:

```text
http://localhost:3000
```

## Como testar

Você pode testar de duas formas:

- usando os arquivos da pasta `http`
- usando ferramentas como `Insomnia`, `Postman` ou `curl`

Se for usar os arquivos `.http`, a ordem mais natural é:

1. cadastrar os gêneros
2. cadastrar as plataformas
3. cadastrar os jogos

Isso ajuda porque o jogo depende de um gênero e pode se relacionar com plataformas já existentes.

## Rotas principais

### Gêneros

- `GET /generos`
- `GET /generos/:id`
- `POST /generos`
- `PUT /generos/:id`
- `DELETE /generos/:id`

### Plataformas

- `GET /plataformas`
- `GET /plataformas/:id`
- `POST /plataformas`
- `PUT /plataformas/:id`
- `DELETE /plataformas/:id`

### Jogos

- `GET /jogos`
- `GET /jogos/:id`
- `POST /jogos`
- `PUT /jogos/:id`
- `PATCH /jogos/:id`
- `DELETE /jogos/:id`

## Exemplos de payload

### Criar gênero

```json
{
  "nome": "RPG"
}
```

### Criar plataforma

```json
{
  "nome": "PC"
}
```

Se quiser, também pode criar uma plataforma já vinculada a jogos existentes:

```json
{
  "nome": "PlayStation 5",
  "jogos": [1, 2]
}
```

### Criar jogo

```json
{
  "titulo": "The Witcher 3",
  "idGenero": 1,
  "idPlataformas": [1, 2]
}
```

## Scripts disponíveis

- `npm run dev`: inicia a API em modo de desenvolvimento com `ts-node`
- `npm run build`: compila o projeto para a pasta `dist`
- `npm start`: executa a versão compilada

## Observação

Se alguma rota retornar erro relacionado a registros inexistentes, confira se você já cadastrou os gêneros e as plataformas antes de cadastrar os jogos.
