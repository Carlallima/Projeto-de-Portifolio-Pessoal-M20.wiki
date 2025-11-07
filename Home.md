Welcome to the Projeto-de-Portifolio-Pessoal-M20 wiki!

#  Relatório de Testes do Projeto de Portfólio Pessoal

## Testes Manuais (Swagger / Postman)
| Nº | Rota | Método | Descrição | Resultado | Status |
|----|-------|---------|------------|-------------|---------|
| 1 | `/api/auth/login` | POST | Login com credenciais válidas | Retornou token | ✅ Passou |
| 2 | `/api/users` | GET | Listar usuários com token | Lista vazia | ⚠️ Ok |
| 3 | `/api/contracts` | POST | Criar contrato | Sucesso | ✅ Passou |
| 4 | `/api/emails` | GET | Listar emails sem token | 401 Unauthorized | ✅ Passou |

---

##  Testes Automatizados (Mocha / Chai / Supertest)

- **Contratos:** 5 testes — ✅ todos passaram  
- **Emails:** 5 testes — ✅ todos passaram  
- **Login:** 3 testes — ✅ todos passaram  
- **Usuários:** 3 testes — ✅ todos passaram  

 **Resumo:** Total de 16 testes automatizados, 100% sucesso!

---

##  Testes de Performance (K6)

- Script executado: `tests/testk6/users.test.js`
- **Configuração:** 10 VUs durante 30s  
- **Resultados:**
  - Requisições bem-sucedidas: 100%
  - Latência média: 120ms
  - Nenhum erro reportado ✅

---

##  Conclusão
Todos os endpoints foram testados com sucesso via Swagger, Postman e testes automatizados.  
O sistema está respondendo corretamente às validações de autenticação, contratos e envio de e-mails.

---

 *Autor(a): Carla Lima*  
 *Data:* Novembro/2025

