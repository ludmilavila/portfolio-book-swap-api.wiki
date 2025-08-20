# 📋 Requisitos Funcionais e Regras de Negócio - Book Swap API

Este documento descreve os **requisitos funcionais** e as **regras de negócio** da **Book Swap API**.

## ✅ Requisitos Funcionais

### 1. Cadastro de Usuário
- Deve ser verificado se o e-mail já foi cadastrado.
- Campos obrigatórios: Nome, e-mail e senha.
- Retornar mensagem clara de sucesso/erro.  
- Endpoint: `POST /usuarios`

### 2. Cadastro de Livro
- O usuário deve poder cadastrar livros para doação/troca.  
- Campos obrigatórios: **título, autor, descrição**.  
- Retornar mensagem clara de sucesso/erro.  
- Endpoint: `POST /livros`

### 3. Cadastro de Interesse
- Usuário registra interesse em livros de outros usuários.  
- Campo obrigatório: **ID do livro desejado**.  
- Retornar mensagem clara de sucesso/erro.  
- Endpoint: `POST /interesses`

### 4. Criação de Match
- Ao existir compatibilidade entre interesse e livro, deve ser possível criar **match**.  
- Match deve vincular os dois usuários. 
- Campos obrigatórios: ID do interesse existente. 
- Retornar mensagem clara de sucesso/erro. 
- Endpoint: `POST /matches`

### 5. Aceitar ou Recusar Troca
- O usuário dono do livro deve poder responder ao match **aceito/recusado**.  
- Campos obrigatórios: status (aceito ou recusado). O sistema deve manter inicialmente o status como pendente até resposta do dono do livro.
- Retornar mensagem clara de sucesso/erro. 
- Endpoint: `POST /matches/{id}/resposta`

### 6. Listagem
- Listar itens do usuário logado:  
  - **Livros** → `GET /livros`  
  - **Interesses** → `GET /interesses`  
- As listagens devem exibir dados claros e completos.

### 7. Autenticação
- Campos obrigatórios: email e senha.
- Deve ser exigida para: cadastro de livros, busca de livros, cadastro de interesses, busca de interesses, criação de match e resposta a match.  
- O token JWT retornado no login deve ser enviado no header Authorization: Bearer <token> em todas as operações autenticadas.
- Usuário não cadastrado não deve conseguir realizar login.
- **Cadastro de usuário** e **login** não precisam de autenticação.

## 📌 Regras de Negócio

1. **Usuário único**: não cadastrar usuários com e-mail já cadastrado.  
2. **Interesse duplicado**: um usuário não pode registrar mais de um interesse **no mesmo livro**.  
3. **Interesse no próprio livro**: um usuário não pode registrar interesse em seus livros.   
4. **Autorização de resposta**: somente usuário dono do livro pode responder `aceito`/`recusado`.  
5. **Exclusividade de livro**: livro com troca **confirmada** não pode gerar novos matches.  

## 🔍 Observações
- Mensagens sempre **claras** de sucesso/erro.  
- Não inclui **chat** ou **logística de entrega**.

## 🔄 Fluxo Básico

1. Usuário se cadastra → `POST /usuarios`
2. Usuário realiza login → `POST /auth/login`
3. Usuário anuncia livros que quer trocar ou doar → `POST /livros`
4. Outro usuário logado cadastra seu interesse em um livro → `POST /interesses`
5. API cria automaticamente o match entre os usuários → `POST /matches`
6. Dono do livro aceita ou recusa → `POST /matches/{id}/resposta`
