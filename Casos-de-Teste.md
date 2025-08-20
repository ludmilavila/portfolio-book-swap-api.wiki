# 📑 Casos de Teste - API Book Swap

Baseado na ISO-29119-3 e adaptado para testes de API.  

---

### CT01 – Login com credenciais válidas  
- **Prioridade:** Alta  
- **Rastreabilidade:** US01  
- **Pré-condições:**  
  - Usuário cadastrado com e-mail e senha válidos.  
- **Requisição:**  
  - `POST /auth/login` com `{ email, senha }` válidos.  
- **Resultado Esperado:**  
  - Retornar Status `200` com `token JWT` válido.  
- **Pós-condições:**  
  - O token JWT pode ser utilizado para acessar endpoints que exigem autenticação.

```gherkin
Dado que o usuário está cadastrado com e-mail e senha válidos
Quando envio a requisição POST /auth/login com o e-mail e senha deste usuário
Então a resposta deve retornar status 200
E o corpo da resposta deve conter um token JWT válido
```

---

### CT02 – Login com senha inválida  
- **Prioridade:** Baixa 
- **Rastreabilidade:** US01 
- **Pré-condições:**  
  - Usuário cadastrado com e-mail e senha válidos.    
- **Requisição:** 
  - `POST /auth/login` com senha incorreta.  
- **Resultado Esperado:** 
  - Retornar Status `401 Unauthorized` com mensagem de erro.

```gherkin
Dado que o usuário está cadastrado com e-mail e senha válidos
Quando envio a requisição POST /auth/login com senha incorreta
Então a resposta deve retornar status 401
E o corpo da resposta deve conter uma mensagem de erro informando que as credenciais são inválidas
```

---

### CT03 – Acesso sem token  
- **Prioridade:** Baixa
- **Rastreabilidade:** US04
- **Pré-condições:**  
  - Usuário cadastrado com e-mail e senha válidos.    
- **Requisição:** 
  - `POST /interesses` sem `Authorization`.  
- **Resultado Esperado:** 
  - Retornar Status `401 Unauthorized` com mensagem de erro

```gherkin
Dado que o usuário está cadastrado com e-mail e senha válidos
Quando envio a requisição POST /interesses sem token de autenticação
Então a resposta deve retornar status 401
E o corpo da resposta deve conter uma mensagem de erro informando que a autenticação é necessária
```

---

### CT04 – Cadastrar usuário válido  
- **Prioridade:** Alta
- **Rastreabilidade:** US02
- **Pré-condições:**  
  - Usuário não deve estar cadastrado.
- **Requisição:** 
  - `POST /usuarios` com `{ nome, e-mail e senha }` válidos.  
- **Resultado Esperado:** 
  - Retornar Status `201 Created` com mensagem de sucesso.  

```gherkin
Dado que o usuário não está cadastrado
Quando envio a requisição POST /usuarios com dados válidos
Então a resposta deve retornar status 201
E o corpo da resposta deve conter uma mensagem de sucesso
```

---

### CT05 – Cadastrar usuário com e-mail já existente
- **Prioridade:** Média
- **Rastreabilidade:** US02
- **Pré-condições:**  
  - Usuário cadastrado com e-mail e senha válidos.
- **Requisição:** 
  - `POST /usuarios` com e-mail já cadastrado.
- **Resultado Esperado:** 
  - Retornar Status `400 Bad Request` informando que e-mail já está cadastrado.  

```gherkin
Dado que o usuário está cadastrado com e-mail e senha válidos
Quando envio a requisição POST /usuarios com o mesmo e-mail
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem informando que o e-mail já está cadastrado
```

---

### CT06 – Cadastrar usuário sem informar campos obrigatórios  
- **Prioridade:** Média
- **Rastreabilidade:** US02
- **Pré-condições:**  
  - Usuário não deve estar cadastrado.
- **Requisição:** 
  - `POST /usuarios` com campos vazios.
- **Resultado Esperado:** 
  - Retornar Status `400 Bad Request` com mensagem de erro.  

```gherkin
Dado que o usuário não está cadastrado
Quando envio a requisição POST /usuarios com campos obrigatórios vazios
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem de erro informando que os campos são obrigatórios
```

---

### CT07 – Cadastrar livro válido 
- **Prioridade:** Alta  
- **Rastreabilidade:** US03
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
- **Requisição:** 
  - `POST /livros` com título, autor e descrição válidos.  
- **Resultado Esperado:** 
  - Retornar status `201 Created` com mensagem de sucesso.  

```gherkin
Dado que o usuário está autenticado
Quando envio a requisição POST /livros com título, autor e descrição válidos
Então a resposta deve retornar status 201
E o corpo da resposta deve conter uma mensagem de sucesso
```

---

### CT08 – Cadastrar livro sem informar campo obrigatório  
- **Prioridade:** Média
- **Rastreabilidade:** US03
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
- **Requisição:** 
  - `POST /livros` com campos vazios.  
- **Resultado Esperado:** 
  - Retornar status `400 Bad Request` com mensagem de erro.  

```gherkin
Dado que o usuário está autenticado
Quando envio a requisição POST /livros com campos obrigatórios vazios
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem de erro
```

---

### CT09 – Listar livros do usuário logado  
- **Prioridade:** Média
- **Rastreabilidade:** US03
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
- **Requisição:** 
  - `GET /livros`.  
- **Resultado Esperado:** 
  - Retornar status `200` com lista de livros cadastrados pelo usuário.  

```gherkin
Dado que o usuário está autenticado
Quando envio a requisição GET /livros
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista de livros cadastrados pelo usuário
```

---

### CT10 – Cadastrar interesse em livro válido  
- **Prioridade:** Alta
- **Rastreabilidade:** US04
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
  - Livros cadastrados e disponibilizados por outros usuários.
- **Requisição:** 
  - `POST /interesses` com id de livro válido (não pertencente ao usuário).  
- **Resultado Esperado:** 
  - Retornar status `201 Created` com mensagem de sucesso.  

```gherkin
Dado que o usuário está autenticado 
E existem livros disponibilizados por outros usuários
Quando envio a requisição POST /interesses com o id de um livro válido
Então a resposta deve retornar status 201
E o corpo da resposta deve conter uma mensagem de sucesso
```

---

### CT11 – Cadastrar interesse no próprio livro  
- **Prioridade:** Média
- **Rastreabilidade:** US04
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
  - Usuário possui livros cadastrados.
- **Requisição:** 
  - `POST /interesses` com id de livro pertencente ao usuário.  
- **Resultado Esperado:** 
  - Retornar status `400 Bad Request` com mensagem de erro.  

```gherkin
Dado que o usuário está autenticado 
E possui livros cadastrados
Quando envio a requisição POST /interesses com id de um livro próprio
Então a resposta deve retornar status 400
E o corpo da resposta deve conter uma mensagem de erro
```

---

### CT12 – Listar interesses  
- **Prioridade:** Alta
- **Rastreabilidade:** US04
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
  - Usuário possui interesses cadastrados.
- **Requisição:** 
  - `GET /interesses`.  
- **Resultado Esperado:** 
  - Retornar status `200` com lista de interesses do usuário.

```gherkin
Dado que o usuário está autenticado
E possui interesses cadastrados
Quando envio a requisição GET /interesses
Então a resposta deve retornar status 200
E o corpo da resposta deve conter a lista de interesses do usuário
```  

---

### CT13 – Criar match  
- **Prioridade:** Alta
- **Rastreabilidade:** US05
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
  - Existir compatibilidade entre interesse e livro.
- **Requisição:** 
  - `POST /matches` com id do interesse existente, vinculando interesse a um livro válido.  
- **Resultado Esperado:** 
  - Retornar Status `201 Created` e match criado com status `pendente`.  

```gherkin
Dado que o usuário está autenticado 
E existe compatibilidade entre interesse e livro
Quando envio a requisição POST /matches com o id do interesse existente
Então a resposta deve retornar status 201
E o corpo da resposta deve conter o match criado com status "pendente"
```

---

### CT14 – Aceitar match  
- **Prioridade:** Média
- **Rastreabilidade:** US05
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
  - Existir match pendente em algum livro do usuário.
- **Requisição:** 
  - `POST /matches/{id}/resposta` com status `aceito`.  
- **Resultado Esperado:** 
  - Retornar Status `200` com mensagem de sucesso.  

```gherkin
Dado que o usuário está autenticado 
E existe um match pendente
Quando envio a requisição POST /matches/{id}/resposta com status "aceito"
Então a resposta deve retornar status 200
E o corpo da resposta deve conter uma mensagem de sucesso
```

---

### CT15 – Recusar match  
- **Prioridade:** Média
- **Rastreabilidade:** US05
- **Pré-condições:**  
  - Usuário cadastrado e autenticado.
  - Existir match pendente em algum livro do usuário.
- **Requisição:** 
  - `POST /matches/{id}/resposta` com status `recusado`.  
- **Resultado Esperado:** 
  - Retornar Status `200` com mensagem de sucesso.  

```gherkin
Dado que o usuário está autenticado 
E existe um match pendente
Quando envio a requisição POST /matches/{id}/resposta com status "recusado"
Então a resposta deve retornar status 200
E o corpo da resposta deve conter uma mensagem de sucesso
```