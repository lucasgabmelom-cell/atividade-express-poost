# atividade-express-poost
# Atividade Express POSTAtividade prática de desenvolvimento de APIs com **Node.js**, **Express** e **TypeScript**, utilizando o método HTTP **POST** e dados enviados no corpo da requisição (body).## Tecnologias utilizadas
Node.js
Express
TypeScript
tsx
## Exercícios### Exercício 1 — MensagemArquivo: ex01-mensagem/src/app.tsRecebe nome, idade e timeFavorito e retorna uma frase personalizada.
Método: POST
Rota: /mensagem
Porta: 8081
### Exercício 2 — SomaArquivo: ex02-soma/src/app.tsRecebe três números, valida os campos e retorna o resultado da soma.
Método: POST
Rota: /soma
Porta: 8081
### Exercício 3 — LoginArquivo: ex03-login/src/app.tsRecebe usuário e senha e verifica as credenciais configuradas no código.
Método: POST
Rota: /login
Porta: 8081
Usuário: admin
Senha: 123456
## Pré-requisitos
Node.js instalado
npm instalado
## Instalação
bash
npm install
## Como executarComo todos os exercícios usam a mesma porta, execute um servidor por vez.### Exercício 1
bash
npx tsx ex01-mensagem/src/app.ts
### Exercício 2
bash
npx tsx ex02-soma/src/app.ts
### Exercício 3
bash
npx tsx ex03-login/src/app.ts
Após iniciar, o servidor ficará disponível em:
text
http://localhost:8081
## Exemplos de requisições### Mensagem
bash
curl -X POST http://localhost:8081/mensagem -H "Content-Type: application/json" -d '{"nome":"Ana","idade":20,"timeFavorito":"Flamengo"}'
Resposta esperada:
text
Olá, Ana! Você tem 20 anos e torce para o Flamengo!
### Soma
bash
curl -X POST http://localhost:8081/soma -H "Content-Type: application/json" -d '{"num1":10,"num2":15,"num3":5}'
Resposta esperada:
json
{
  "mensagem": "O resultado da soma é 30",
  "resultado": 30
}
### Login
bash
curl -X POST http://localhost:8081/login -H "Content-Type: application/json" -d '{"usuario":"admin","senha":"123456"}'
Resposta esperada:
json
{
  "mensagem": "Login realizado com sucesso! Bem-vindo, admin!"
}
## Observações
Os servidores usam express.json() para interpretar requisições JSON.
São retornados códigos HTTP como 200, 400 e 401 conforme o resultado da operação.
As requisições podem ser testadas pelo terminal com curl, pelo Insomnia ou pelo Postman.