# Endpoints

## Vendedor
### Criar um novo vendedor
```
Method: POST
PATH: /api/vendedor/
Success Status Code: 201
```
Body Example:
```json
{
 "nome": "John Wiker",
 "email": "john_wiker@gmail.com",
}
```
Body Response:
```json
{
 "id": 1,
 "name": "John Wiker",
 "email": "john_wiker@gmail.com",
}
```
### Listar todos os vendedores
```
Method: GET
PATH: /api/vendedor/
Success Status Code: 200
```
Body Response:
```json
{
 "id": 1,
 "nome": "John Wiker",
 "email": "john_wiker@gmail.com",
 "comissao": 200.5
},
{
 "id": 2,
 "nome": "Luke Skywalker",
 "email": "luke_skywalker@gmail.com",
 "comissao": 8.5
},
```

### Listar todas as vendas de um vendedor
```
Method: GET
PATH: /api/vendedor/{id}/vendas
Success Status Code: 200
```
Body Response:
```json
{
 "id": 1,
 "nome": "John Wiker",
 "email": "john_wiker@gmail.com",
 "comissao": 85,
 "valor": 1000,
 "data": "2023-11-09 16:46:00"
},
{
 "id": 2,
 "nome": "John Wiker",
 "email": "john_wiker@gmail.com",
 "comissao": 8.5,
 "valor": 100,
 "data": "2023-11-10 10:00:00"
},
```
-----------------------------------------------------------------------------
## Vendas
### Lançar uma nova venda
```
Method: POST
PATH: /api/venda/
Success Status Code: 201
```
Body Example:
```json
{
 "vendedor_id": 1,
 "valor": 1000
}
```
Body Response:
```json
{
 "id": 1,
 "nome": "John Wiker",
 "email": "john_wiker@gmail.com",
 "comissao": 85,
 "valor": 1000,
 "data": "2023-11-09 16:46"
}
```
