# Formula One API - Guia de Estudos DIO

Este projeto é um guia de estudos da [DIO](https://www.dio.me/) com o professor Felipão, focado em Node.js utilizando Fastify.

## Descrição

Uma API simples para consulta de equipes e pilotos de Fórmula 1, desenvolvida como material didático para praticar conceitos de backend com Node.js e TypeScript.

## Tecnologias Utilizadas
- Node.js
- TypeScript
- Fastify
- @fastify/cors

## Instalação

1. Clone o repositório:
	 ```bash
	 git clone <url-do-repositorio>
	 ```
2. Instale as dependências:
	 ```bash
	 npm install
	 ```

## Como Executar

- Para rodar em modo desenvolvimento:
	```bash
	npm run start:dev
	```
- Para rodar em modo watch (auto-reload):
	```bash
	npm run start:watch
	```
- Para gerar build de produção:
	```bash
	npm run dist
	```

## Rotas Disponíveis

- `GET /teams` - Lista todas as equipes de Fórmula 1
- `GET /drivers` - Lista todos os pilotos
- `GET /drivers/:id` - Busca um piloto pelo ID

## Exemplo de Resposta

### /teams
```json
{
	"teams": [
		{"id":1, "name": "MacLaren", "base":"Woking, United Kingdom"},
		{"id":2, "name": "Mercedes", "base":"Brackley, United Kingdom"},
		{"id":2, "name": "Red Bull Racing", "base":"Milton Keynes, United Kingdom"}
	]
}
```

### /drivers
```json
{
	"drivers": [
		{"id":1 , "name":"Max Verstappen", "team": "red Bull Racing"},
		{"id":2 , "name":"Lewis Hamilton", "team": "Ferrari"},
		{"id":3 , "name":"Lando Norris", "team": "McLaren"}
	]
}
```

---

Projeto para fins educacionais. Sinta-se à vontade para estudar, modificar e experimentar!
