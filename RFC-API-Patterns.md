# Padrões de Datas
Todas as datas expostas nas APIs seguiram o padrão [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) (2012-04-23T18:25:43.511Z)

# Null e valores vazios
## Atributos
Quando um valor não existir, o valor da propriedade no JSON sera NULL.  
Exemplo:  
``` json
{
    "customer": {
        "brithDate": "1997-04-18",
        "phoneNumber": null,
        "email": null,
        "referenceNumber": null
    }
}
```
## Objetos
No caso de um objeto não existir, sera retornado null.  
Exemplo com audit presente:  
``` json
{
    "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
    "model": "A1",
    "expirationDate": "2025-08-23",
    "issueDate": "2024-08-23",
    "audit": {
        "createdAt": "2024-08-23",
        "updatedAt": "2024-08-23"
    }
}
```
Exemplo com audit não presente:
```json
{
    "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
    "model": "A1",
    "expirationDate": "2025-08-23",
    "issueDate": "2024-08-23",
    "audit": null
}
```

## Arrays
Quando os valores do array não existirem, sera retornado um array vazio.  
Exemplo com certificates presente:
```json
{
    "data": {
        "customer": {
            "id": "e3e8de7c-d0b1-4d46-8c9a-df28e2e62526",
            "name": "Mateus Gomes da Silva Cardoso"
        },
        "certificates": [
            {
                "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                "model": "A1",
                "expirationDate": "2025-08-23",
                "issueDate": "2024-08-23",
                "audit": {
                    "createdAt": "2024-08-23",
                    "updatedAt": "2024-08-23"
                }
            }
        ]
    }
}
```
Exemplo com certificates não presente:
```json
{
    "data": {
        "customer": {
            "id": "e3e8de7c-d0b1-4d46-8c9a-df28e2e62526",
            "name": "Mateus Gomes da Silva Cardoso"
        },
        "certificates": []
    }
}
```