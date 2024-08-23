Create Customer | POST -> /api/v1/customers  
Update Customer | PUT -> /api/v1/customers/{ID}  
DELETE Customer | DELETE -> /api/v1/customers/{ID}  
Find Customer   | GET -> /api/v1/customers/{ID}  
Search Customer | GET -> /api/v1/customers (Aqui vai ter vários query params)  

# Create Customer
* Método: POST
* URL: /api/v1/customers
### Request Body

| Path                          | Type  | Required  | Description             |  Observation |
|-------------------------------|-------|-----------|-------------------------|--------------|
|data.customer.name             |String |SIM        |Full name of the customer|              |
|data.customer.cpf              |String |SIM        |CPF number               |              |
|data.customer.brithDate        |String |SIM        |Date of birth            |              |
|data.customer.phoneNumber      |String |SIM        |Contact phone number     |              |
|data.customer.email            |String |SIM        |Contact email address    |              |
|data.customer.referenceNumber  |String |SIM        |                         |              |
|data.certificate.model         |String |SIM        |                         |              |
|data.certificate.expirationDate|String |SIM        |                         |              |
|data.certificate.issueDate     |String |SIM        |                         |              |
```json
{
    "data": {
        "customer": {
            "name": "string",
            "cpf": "string",
            "brithDate": "string",
            "phoneNumber": "string",
            "email": "string",
            "referenceNumber": "string"
        },
        "certificate": {
            "model": "string",
            "expiration_date": "string",
            "issue_date": "string"   
        }
    }
}
```
### Response Body
```json
{
    "data": {
        "customer": {
            "id": "string",
            "name": "string",
            "cpf": "string",
            "brithDate": "string",
            "phoneNumber": "string",
            "email": "string",
            "referenceNumber": "string",
        },
        "certificate": {
            "model": "string",
            "expiration_date": "string",
            "issue_date": "string"   
        },
        "audit": {
            "createdAt": "string",
            "updatedAt": "string"
        }
    }
}
```