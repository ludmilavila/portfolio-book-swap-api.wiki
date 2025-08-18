# Requisitos Não Funcionais de Performance - Book Swap API

Este documento descreve os **requisitos não funcionais de performance** da **Book Swap API**, definindo critérios mínimos de desempenho que a API deve atender sob condições de carga simulada. Os testes devem ser realizados utilizando a ferramenta **K6**, permitindo monitoramento de métricas de tempo de resposta, taxa de falha, throughput e uso de usuários virtuais.

## 1. Desempenho / Tempo de Resposta
- 90% das requisições (`http_req_duration p(90)`) devem ser atendidas em menos de 3 segundos.
- Nenhuma requisição deve demorar mais de 5 segundos (`http_req_duration max < 5000ms`).
- O tempo médio de resposta (`http_req_duration avg`) deve ser monitorado para detectar possíveis regressões de performance.

## 2. Confiabilidade / Taxa de Falha
- A taxa de falha de requisições (`http_req_failed rate`) deve ser menor que 1%.
- Todas as respostas HTTP devem retornar códigos de status válidos (200, 201); erros 4xx ou 5xx devem ser contabilizados na taxa de falha.

## 3. Capacidade / Escalabilidade
- O sistema deve suportar um número crescente de usuários virtuais (`vus`) sem degradação significativa do desempenho.
- O teste de carga deve incluir picos de usuários (`vus_max`) para validar a escalabilidade da API.
- O throughput (`http_reqs`) deve ser monitorado para assegurar que a API consiga processar o número esperado de requisições por segundo.

## 4. Estabilidade / Iterações
- A duração média de cada iteração (`iteration_duration`) deve ser monitorada para identificar possíveis gargalos ou instabilidades.

## 5. Monitoramento e Alertas
- Todas as métricas (tempo de resposta, taxa de falha, throughput e uso de usuários virtuais) devem ser registradas.

## 6. Thresholds Resumidos
| Métrica | Critério de Aceitação |
|---------|---------------------|
| `http_req_duration p(90)` | < 3s |
| `http_req_duration max` | < 5s |
| `http_req_failed rate` | < 1% |

## Observação
Atualmente, os testes de performance foram realizados apenas no endpoint **POST /usuarios**.  
Os requisitos listados são aplicáveis a todos os endpoints da API, mas os resultados ainda precisam ser validados para os demais.
