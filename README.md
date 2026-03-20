# projeto-clinica
api para agendamento de exames 
Esse projeto consiste em uma aplicação web desenvolvida para informatizar o processo de agendamento de consultas medicas 

ele permite que tenha cadastro e autenticação do paciente com verificação de disponibilidade, integração com APIs externas para consulta de endereço (CEP) e previsão do clima, além de um painel administrativo para visualização dos atendimentos.



Funcionalidades

Cadastro e login de usuários (JWT)

Agendamento de consultas

Validação de horários disponíveis

Consulta automática de endereço via CEP

Integração com API de clima

Painel com listagem de consultas

Rotas protegidas com autenticação

Tecnologias Utilizadas

Backend:

Node.js

Express

MongoDB (Mongoose)

JWT (Json Web Token)

Axios

Frontend:

Vue.js

Axios

Vite

APIs Utilizadas

ViaCEP (consulta de endereço por CEP)

OpenWeatherMap (previsão do clima)

Como executar o projeto

Backend
cd backend
npm install
npm run dev

Crie um arquivo .env com:

JWT_SECRET=123456
MONGO_URI=sua_string_do_mongodb
Frontend
cd frontend
npm install
npm run dev

Acesse no navegador:

http://localhost:5173

cadastre seu email e senha

e faça seu login

escolha o dia e a hora da consulta e seu cep 


atualize a pagina lá estará a data marcada com o clima do dia a hora e a cidade do cep inserido 


projeto para fins academicos
