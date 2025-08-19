# 📑 Plano de Teste - Book Swap API

Baseado na ISO-29119-3.  

---

## 1. Épico e Estimativa Geral de Esforço em Testes  

**Épico:** Gerenciamento de troca e doação de livros  
**Esforço:** Médio  

---

## 2. User Stories e Estimativa de Esforço em Testes  

| Código | Grupo de Endpoints | Descrição | Esforço |
|--------|-------------------|-----------|---------|
| US01 | Autenticação | Login de usuários | Baixo |
| US02 | Usuários | Cadastro de usuários | Baixo |
| US03 | Livros | Cadastro e listagem de livros | Médio |
| US04 | Interesses | Cadastro e listagem de interesses | Médio |
| US05 | Matches | Criação e resposta de matches | Médio |

---

## 3. Condições de Teste e Camadas  

### US01 – Autenticação (`/auth/login`)  
| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| 1 | Login com credenciais válidas | Token JWT retornado | API |
| 2 | Login com senha inválida | Erro de autenticação | API |
| 3 | Acessar endpoint protegido sem token | Retornar erro 401 (não autorizado) | API |

---

### US02 – Usuários (`/usuarios`)  
| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| 1 | Cadastrar usuário com dados válidos | Usuário cadastrado com sucesso | API |
| 2 | Cadastrar usuário com e-mail já existente | Erro informando que e-mail já está cadastrado. | API |
| 3 | Cadastrar usuário sem campos obrigatórios | Erro de validação | API |

---

### US03 – Livros (`/livros`)  
| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| 1 | Cadastrar livro com título, autor e descrição | Livro cadastrado com sucesso | API |
| 2 | Cadastrar livro sem campo obrigatório | Erro de validação | API |
| 3 | Listar livros do usuário logado | Retornar lista de livros cadastrados | API |

---

### US04 – Interesses (`/interesses`)  
| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| 1 | Cadastrar interesse em livro válido | Interesse cadastrado com sucesso | API |
| 2 | Cadastrar interesse no próprio livro | Retornar erro de validação | API |
| 3 | Listar interesses do usuário logado | Retornar lista de interesses cadastrados | API |

---

### US05 – Matches (`/matches`)  
| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| 1 | Criar match entre interesse e livro | Match criado com status pendente | API |
| 2 | Aceitar match | Status atualizado para "aceito" | API |
| 3 | Recusar match | Status atualizado para "recusado" | API |

---

## 4. Missões de Teste Exploratório  

- Explorar **cadastro e autenticação de usuários**, verificando integridade dos dados e mensagens de erro.  
- Explorar **cadastro de livros e interesses**, garantindo que regras de negócio (ex.: não cadastrar interesse no próprio livro) sejam aplicadas.  
- Explorar **criação e resposta de matches**, confirmando que os estados pendente/aceito/recusado sejam mantidos corretamente.  

---

## 5. Testes Não-Funcionais  

| Tipo       | Teste                                                                 | Resultado Esperado |
|------------|----------------------------------------------------------------------|--------------------|
| Performance | Avaliar tempo de resposta da requisição sob carga de 50 usuários virtuais simulados no K6 | - `http_req_duration p(90) < 3000 ms` <br> - `http_req_duration max < 5000 ms` <br> - `http_req_failed rate < 1%` |

---

## 6. Automação de Testes  

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| 1 | Cadastro de usuário válido | Usuário cadastrado com sucesso | API |
| 2 | Login válido | Token retornado | API |
| 3 | Cadastro de livro | Livro cadastrado com sucesso | API |
| 4 | Cadastro de interesse em livro | Interesse cadastrado com sucesso | API |
| 5 | Criação de match | Match pendente criado com sucesso | API |
| 6 | Resposta ao match | Status atualizado com sucesso | API |

**Ferramentas:** Mocha, Chai, Supertest 

---

## 7. Mapeamento dos Dados de Teste  

| Dado                                               | Tipo                      | Responsável | Status        |
|----------------------------------------------------|---------------------------|-------------|---------------|
| Usuário padrão (id: 1, nome: "Usuário Teste 1", email: teste1@teste.com, senha: 654321) | Dados em memória | Ludmila | Disponível |
| Livro padrão (id: 1, título: "Poder sem Limites", autor: Anthony Robbins, usuarioId: 1, disponivel: true) | Dados em memória | Ludmila | Disponível |

📌 Observação:  
Os dados listados são criados **apenas durante a execução dos testes automatizados**, por meio da função `seed()` do arquivo `data.js`.  
Eles não estão disponíveis na execução normal da API.  
Portanto:  
- Nos testes automatizados, os dados podem ser utilizados.  
- Para testes manuais (ex.: Postman), é necessário cadastrar usuários e livros via endpoints antes de utilizá-los.

---

## 8. Defeitos Conhecidos  

| ID | Defeito | Camada |
|----|---------|--------|
| BUG-002 | API está permitindo cadastrar usuário com e-mail já cadastrado anteriormente | API |