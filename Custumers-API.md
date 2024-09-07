<details>
  <summary><h1>Create Customer</h1></summary>
  
* Method: POST
* URL: /api/v1/customers

<h2>Request Body</h2>

| Path                              | Type  | Required  | Description                       |  Observation            |
|-----------------------------------|-------|-----------|-----------------------------------|-------------------------|
|data.customer.name                 |String |SIM        |Full name of the customer          |                         |
|data.customer.document             |String |SIM        |CPF or CNPJ number                 |                         |
|data.customer.brithDate            |String |SIM        |Date of birth                      |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.customer.phoneNumber          |String |SIM        |Contact phone number               |                         |
|data.customer.email                |String |SIM        |Contact email address              |                         |
|data.customer.referenceNumber      |String |SIM        |External ID provided by the company|                         |
|data.certificates[*].model         |String |SIM        |Enum (A1, A3, NEOID)               |                         |
|data.certificates[*].expirationDate|String |SIM        |Expiry date of the certificate     |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].issueDate     |String |SIM        |Issue date of the certificate      |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|

<h3>Payload Example</h3>

```json
{
    "data": {
        "customer": {
            "name": "Mateus Gomes da Silva Cardoso",
            "document": "85251056435",
            "brithDate": "1997-04-18T00:00:00.000Z",
            "phoneNumber": "+5561922222222",
            "email": "mateus@gmail.com",
            "referenceNumber": "39494944",
            "certificates": [
                {
                    "model": "A1",
                    "expirationDate": "2025-08-23T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z"
                },
                {
                    "model": "A3",
                    "expirationDate": "2026-11-10T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z"
                }
            ]
        }
    }
}
```

<h2> Response Body </h2>

| Path                               | Type  | Required  | Description                                     |  Observation            |
|------------------------------------|-------|-----------|-------------------------------------------------|-------------------------|
|data.customer.id                    |String |SIM        |Custumer Id (Database Id)                        |                         |
|data.customer.name                  |String |SIM        |Full name of the customer                        |                         |
|data.customer.document              |String |SIM        |CPF or CNPJ number                               |                         |
|data.customer.brithDate             |String |SIM        |Date of birth                                    |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.customer.phoneNumber           |String |SIM        |Contact phone number                             |                         |
|data.customer.email                 |String |SIM        |Contact email address                            |                         |
|data.customer.referenceNumber       |String |SIM        |External ID provided by the company              |                         |
|data.certificates[*].id             |String |SIM        |Certificate Id (Database Id)                     |                         |
|data.certificates[*].model          |String |SIM        |Enum (A1, A3, NEOID)                             |                         |
|data.certificates[*].expirationDate |String |SIM        |Expiry date of the certificate                   |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].issueDate      |String |SIM        |Issue date of the certificate                    |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].audit.createdAt|String |SIM        |Date of when the certificate was registered      |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].audit.updatedAt|String |SIM        |Date of the last update to the certificate record|[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.audit.createdAt                |String |SIM        |Date of when the customer was registered         |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.audit.updatedAt                |String |SIM        |Date of the last update to the customer record   |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|

<h3>Payload Example</h3>

```json
{
    "data": {
        "customer": {
            "id": "e3e8de7c-d0b1-4d46-8c9a-df28e2e62526",
            "name": "Mateus Gomes da Silva Cardoso",
            "document": "85251056435",
            "brithDate": "1997-04-18T00:00:00.000Z",
            "phoneNumber": "+5561922222222",
            "email": "mateus@gmail.com",
            "referenceNumber": "39494944",
            "certificates": [
                {
                    "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                    "model": "A1",
                    "expirationDate": "2025-08-23T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z",
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                },
                {
                    "id": "2c28d9ae-0a58-4cf3-be59-4515f172d76e",
                    "model": "A3",
                    "expirationDate": "2026-11-10T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z",
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                }
            ],
            "audit": {
                "createdAt": "2024-08-23T00:00:00.000Z",
                "updatedAt": "2024-08-23T00:00:00.000Z"
            }
        }
    }
}
```

</details>

<details>
  <summary><h1>Update Customer</h1></summary>
  
* Method: PUT
* URL: /api/v1/customers/{ID}

<h2>Path Variable</h2>

| Name                          | Type  | Required  | Description                       |  Observation            |
|-------------------------------|-------|-----------|-----------------------------------|-------------------------|
|ID                             |String |SIM        |Custumer Id (Database Id)          |                         |

<h2>Request Body</h2>

| Path                              | Type  | Required  | Description                       |  Observation            |
|-----------------------------------|-------|-----------|-----------------------------------|-------------------------|
|data.customer.name                 |String |SIM        |Full name of the customer          |                         |
|data.customer.document             |String |SIM        |CPF or CNPJ                        |                         |
|data.customer.brithDate            |String |SIM        |Date of birth                      |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.customer.phoneNumber          |String |SIM        |Contact phone number               |                         |
|data.customer.email                |String |SIM        |Contact email address              |                         |
|data.customer.referenceNumber      |String |SIM        |External ID provided by the company|                         |
|data.certificates[*].id            |String |SIM        |Certificate Id (Database Id)       |                         |
|data.certificates[*].model         |String |SIM        |Enum (A1, A3, NEOID)               |                         |
|data.certificates[*].expirationDate|String |SIM        |Expiry date of the certificate     |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].issueDate     |String |SIM        |Issue date of the certificate      |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|

<h3>Payload Example</h3>

```json
{
    "data": {
        "customer": {
            "name": "Mateus Gomes da Silva Cardoso",
            "document": "85251056435",
            "brithDate": "1997-04-18T00:00:00.000Z",
            "phoneNumber": "+5561922222222",
            "email": "mateus@gmail.com",
            "referenceNumber": "39494944",
            "certificates": [
                {
                    "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                    "model": "A1",
                    "expirationDate": "2024-08-23T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z"
                },
                {
                    "id": "2c28d9ae-0a58-4cf3-be59-4515f172d76e",
                    "model": "A3",
                    "expirationDate": "2026-11-10T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z"
                }
            ]
        }
    }
}
```

<h2> Response Body </h2>

| Path                               | Type  | Required  | Description                                     |  Observation            |
|------------------------------------|-------|-----------|-------------------------------------------------|-------------------------|
|data.customer.id                    |String |SIM        |Custumer Id (Database Id)                        |                         |
|data.customer.name                  |String |SIM        |Full name of the customer                        |                         |
|data.customer.document              |String |SIM        |CPF or CNPJ                                      |                         |
|data.customer.brithDate             |String |SIM        |Date of birth                                    |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.customer.phoneNumber           |String |SIM        |Contact phone number                             |                         |
|data.customer.email                 |String |SIM        |Contact email address                            |                         |
|data.customer.referenceNumber       |String |SIM        |External ID provided by the company              |                         |
|data.certificates[*].id             |String |SIM        |Certificate Id (Database Id)                     |                         |
|data.certificates[*].model          |String |SIM        |Enum (A1, A3, NEOID)                             |                         |
|data.certificates[*].expirationDate |String |SIM        |Expiry date of the certificate                   |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].issueDate      |String |SIM        |Issue date of the certificate                    |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].audit.createdAt|String |SIM        |Date of when the certificate was registered      |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].audit.updatedAt|String |SIM        |Date of the last update to the certificate record|[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.audit.createdAt                |String |SIM        |Date of when the customer was registered         |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.audit.updatedAt                |String |SIM        |Date of the last update to the customer record   |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|

<h3>Payload Example</h3>

```json
{
    "data": {
        "customer": {
            "id": "e3e8de7c-d0b1-4d46-8c9a-df28e2e62526",
            "name": "Mateus Gomes da Silva Cardoso",
            "document": "85251056435",
            "brithDate": "1997-04-18T00:00:00.000Z",
            "phoneNumber": "+5561922222222",
            "email": "mateus@gmail.com",
            "referenceNumber": "39494944",
            "certificates": [
                {
                    "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                    "model": "A1",
                    "expirationDate": "2025-08-23T00:00:00.000Z",
                    "issueDate": "2024-08-23",
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                },
                {
                    "id": "2c28d9ae-0a58-4cf3-be59-4515f172d76e",
                    "model": "A3",
                    "expirationDate": "2026-11-10T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z",
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                }
            ],
            "audit": {
                "createdAt": "2024-08-23T00:00:00.000Z",
                "updatedAt": "2024-08-23T00:00:00.000Z"
            }
        }
    }
}
```

</details>

<details>
  <summary><h1>Delete Customer</h1></summary>
  
* Method: DELETE
* URL: /api/v1/customers/{ID}

<h2>Path Variable</h2>

| Name                          | Type  | Required  | Description                       |  Observation            |
|-------------------------------|-------|-----------|-----------------------------------|-------------------------|
|ID                             |String |SIM        |Custumer Id (Database Id)          |                         |

<h2> Response Body </h2>

Responde body will 204 No Content

</details>

<details>
  <summary><h1>Find Customer</h1></summary>
  
* Method: GET
* URL: /api/v1/customers/{ID}

<h2>Path Variable</h2>

| Name                          | Type  | Required  | Description                       |  Observation            |
|-------------------------------|-------|-----------|-----------------------------------|-------------------------|
|ID                             |String |SIM        |Custumer Id (Database Id)          |                         |

<h2> Response Body </h2>

| Path                               | Type  | Required  | Description                                      |  Observation            |
|------------------------------------|-------|-----------|--------------------------------------------------|-------------------------|
|data.customer.id                    |String |SIM        |Custumer Id (Database Id)                         |                         |
|data.customer.name                  |String |SIM        |Full name of the customer                         |                         |
|data.customer.document              |String |SIM        |CPF or CNPJ                                       |                         |
|data.customer.brithDate             |String |SIM        |Date of birth                                     |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.customer.phoneNumber           |String |SIM        |Contact phone number                              |                         |
|data.customer.email                 |String |SIM        |Contact email address                             |                         |
|data.customer.referenceNumber       |String |SIM        |External ID provided by the company               |                         |
|data.certificates[*].id             |String |SIM        |Certificate Id (Database Id)                      |                         |
|data.certificates[*].model          |String |SIM        |Enum (A1, A3, NEOID)                              |                         |
|data.certificates[*].expirationDate |String |SIM        |Expiry date of the certificate                    |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].issueDate      |String |SIM        |Issue date of the certificate                     |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].audit.createdAt|String |SIM        |Date of when the certificate was registered       |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].audit.updatedAt|String |SIM        |Date of the last update to the certificate record |Check the API Pattern RFC|
|data.audit.createdAt                |String |SIM        |Date of when the customer was registered          |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.audit.updatedAt                |String |SIM        |Date of the last update to the customer record    |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|

<h3>Payload Example</h3>

```json
{
    "data": {
        "customer": {
            "id": "e3e8de7c-d0b1-4d46-8c9a-df28e2e62526",
            "name": "Mateus Gomes da Silva Cardoso",
            "document": "85251056435",
            "brithDate": "1997-04-18T00:00:00.000Z",
            "phoneNumber": "+5561922222222",
            "email": "mateus@gmail.com",
            "referenceNumber": "39494944",
            "certificates": [
                {
                    "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                    "model": "A1",
                    "expirationDate": "2025-08-23T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z",
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                },
                {
                    "id": "2c28d9ae-0a58-4cf3-be59-4515f172d76e",
                    "model": "A3",
                    "expirationDate": "2026-11-10T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z",
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                }
            ],
            "audit": {
                "createdAt": "2024-08-23T00:00:00.000Z",
                "updatedAt": "2024-08-23T00:00:00.000Z"
            }
        },
    }
}
```

</details>

<details>
  <summary><h1>Find Customer and Notifications</h1></summary>
  
* Method: GET
* URL: /api/v1/customers/{ID}/notifications

<h2>Path Variable</h2>

| Name                          | Type  | Required  | Description                       |  Observation            |
|-------------------------------|-------|-----------|-----------------------------------|-------------------------|
|ID                             |String |SIM        |Custumer Id (Database Id)          |                         |

<h2> Response Body </h2>

| Path                                | Type  | Required  | Description                                                 |  Observation            |
|-------------------------------------|-------|-----------|-------------------------------------------------------------|-------------------------|
|data.customer.id                     |String |SIM        |Custumer Id (Database Id)                                    |                         |
|data.customer.name                   |String |SIM        |Full name of the customer                                    |                         |
|data.customer.document               |String |SIM        |CPF or CNPJ                                                  |                         |
|data.customer.brithDate              |String |SIM        |Date of birth                                                |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.customer.phoneNumber            |String |SIM        |Contact phone number                                         |                         |
|data.customer.email                  |String |SIM        |Contact email address                                        |                         |
|data.customer.referenceNumber        |String |SIM        |External ID provided by the company                          |                         |
|data.certificates[*].id              |String |SIM        |Certificate Id (Database Id)                                 |                         |
|data.certificates[*].model           |String |SIM        |Enum (A1, A3, NEOID)                                         |                         |
|data.certificates[*].expirationDate  |String |SIM        |Expiry date of the certificate                               |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].issueDate       |String |SIM        |Issue date of the certificate                                |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].audit.createdAt |String |SIM        |Date of when the certificate was registered                  |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.certificates[*].audit.updatedAt |String |SIM        |Date of the last update to the certificate record            |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.notifications[*].id             |String |SIM        |Notification Id (Database Id)                                |                         |
|data.notifications[*].type           |String |SIM        |Type of notification. e.g., Birthday, Certificate            |                         |
|data.notifications[*].triggerDate    |String |SIM        |Date when the notification is to be sent                     |                         |
|data.notifications[*].triggeredDate  |String |Não        |Date when the notification was sent                          |                         |
|data.notifications[*].isManualTrigger|String |Não        |Boolean indicating if the notification was triggered manually|                         |
|data.notifications[*].audit.createdAt|String |SIM        |Timestamp of when the notification was created               |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.notifications[*].audit.updatedAt|String |SIM        |When the register was updated                                |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.audit.createdAt                 |String |SIM        |Date of when the customer was registered                     |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.audit.updatedAt                 |String |SIM        |Date of the last update to the customer record               |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|

<h3>Payload Example</h3>

```json
{
    "data": {
        "customer": {
            "id": "e3e8de7c-d0b1-4d46-8c9a-df28e2e62526",
            "name": "Mateus Gomes da Silva Cardoso",
            "document": "85251056435",
            "brithDate": "1997-04-18T00:00:00.000Z",
            "phoneNumber": "+5561922222222",
            "email": "mateus@gmail.com",
            "referenceNumber": "39494944",
            "certificates": [
                {
                    "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                    "model": "A1",
                    "expirationDate": "2025-08-23T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z",
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                },
                {
                    "id": "2c28d9ae-0a58-4cf3-be59-4515f172d76e",
                    "model": "A3",
                    "expirationDate": "2026-11-10T00:00:00.000Z",
                    "issueDate": "2024-08-23T00:00:00.000Z",
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                }
            ],
            "notifications": [
                {
                    "id": "79aae333-9045-4269-a2da-5d458b170b61",
                    "type": "BIRTHDAY",
                    "triggerDate": "2025-04-18T00:00:00.000Z",
                    "triggeredDate": null,
                    "isManualTrigger": null,
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                },
                {
                    "id": "d5cf4391-d803-4fec-a94c-db4f53182ea3",
                    "type": "CERTIFICATE_EXPIRATION",
                    "triggerDate": "2024-08-20T00:00:00.000Z",
                    "triggeredDate": null,
                    "isManualTrigger": null,
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                },
                {
                    "id": "f1fb60c5-6ef0-46f5-9e92-bcafb310ead1",
                    "type": "CERTIFICATE_EXPIRATION",
                    "triggerDate": "2026-11-08T00:00:00.000Z",
                    "triggeredDate": null,
                    "isManualTrigger": null,
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                }
            ],
            "audit": {
                "createdAt": "2024-08-23T00:00:00.000Z",
                "updatedAt": "2024-08-23T00:00:00.000Z"
            }
        }
    }
}
```

</details>

<details>
  <summary><h1>Search Customer</h1></summary>
  
* Method: GET
* URL: /api/v1/customers

<h2>Query Params</h2>

| Name                          | Type  | Required  | Description                                  |  Observation            |
|-------------------------------|-------|-----------|----------------------------------------------|-------------------------|
|pageNumber                     |Number |SIM        |The requested page number                     |                         |
|pageSize                       |Number |NÃO        |The requested page size                       |                         |
|sortDirection                  |String |NÃO        |Page order                                    |ASC, DESC                |
|createdAt                      |String |NÃO        |Date to be used to filter                     |                         |
|updatedAt                      |String |NÃO        |Date to be used to filter                     |                         |
|id                             |String |NÃO        |Custumer Id (Database Id)                     |                         |
|name                           |String |NÃO        |Full name of the customer                     |                         |
|document                       |String |NÃO        |CPF or CNPJ                                   |                         |
|brithDate                      |String |NÃO        |Date of birth                                 |                         |
|phoneNumber                    |String |NÃO        |Contact phone number                          |                         |
|email                          |String |NÃO        |Contact email address                         |                         |
|referenceNumber                |String |NÃO        |External ID provided by the company           |                         |
|certificateId                  |String |NÃO        |Certificate Id (Database Id)                  |                         |
|certificateModel               |String |NÃO        |Enum (A1, A3, NEOID)                          |                         |
|certificateExpirationDate      |String |NÃO        |Expiry date of the certificate                |                         |
|certificateIssueDate           |String |NÃO        |Issue date of the certificate                 |                         |

<h3>URL Example</h3>

`/api/v1/customers?pageNumber=1&pageSize=10&sortDirection=ASC&createdAt=2024-04-24T00:00:00.000Z&updatedAt=2025-04-22T00:00:00.000Z&id=e3e8de7c-d0b1-4d46-8c9a-df28e2e62526&name=Mateus&document=85251056435&brithDate=1997-04-18T00:00:00.000Z&phoneNumber=61922222222&email=mateus@gmail&referenceNumber=39494944&certificateId=2c28d9ae-0a58-4cf3-be59-4515f172d76e&certificateModel=A1&certificateExpirationDate=2025-08-23T00:00:00.000Z&certificateIssueDate=2024-08-23T00:00:00.000Z`

<h2> Response Body </h2>

| Path                                         | Type  | Required  | Description                                      |  Observation            |
|----------------------------------------------|-------|-----------|--------------------------------------------------|-------------------------|
|data.page.number                              |Number |SIM        |The requested page number                         |                         |
|data.page.size                                |Number |SIM        |The requested page size                           |                         |
|data.page.sortDirection                       |String |SIM        |Page order                                        |                         |
|data.page.createdAt                           |String |SIM        |Date to be used to filter                         |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.page.updatedAt                           |String |SIM        |Date to be used to filter                         |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.result[*].customer.id                    |String |SIM        |Custumer Id (Database Id)                         |                         |
|data.result[*].customer.name                  |String |SIM        |Full name of the customer                         |                         |
|data.result[*].customer.document              |String |SIM        |CPF or CNPJ                                       |                         |
|data.result[*].customer.brithDate             |String |SIM        |Date of birth                                     |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.result[*].customer.phoneNumber           |String |SIM        |Contact phone number                              |                         |
|data.result[*].customer.email                 |String |SIM        |Contact email address                             |                         |
|data.result[*].customer.referenceNumber       |String |SIM        |External ID provided by the company               |                         |
|data.result[*].certificates[*].id             |String |SIM        |Certificate Id (Database Id)                      |                         |
|data.result[*].certificates[*].model          |String |SIM        |Enum (A1, A3, NEOID)                              |                         |
|data.result[*].certificates[*].expirationDate |String |SIM        |Expiry date of the certificate                    |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.result[*].certificates[*].issueDate      |String |SIM        |Issue date of the certificate                     |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.result[*].certificates[*].audit.createdAt|String |SIM        |Date of when the certificate was registered       |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.result[*].certificates[*].audit.updatedAt|String |SIM        |Date of the last update to the certificate record |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.result[*].audit.createdAt                |String |SIM        |Date of when the customer was registered          |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|
|data.result[*].audit.updatedAt                |String |SIM        |Date of the last update to the customer record    |[Check the API Pattern RFC](https://github.com/gina-system/gina-system-backend/wiki/RFC-API-Patterns#padr%C3%B5es-de-datas)|

<h3>Payload Example</h3>

```json
{
    "data": {
        "page": {
            "number": 1,
            "size": 10,
            "sortDirection": "ASC",
            "createdAt": "2024-04-22T00:00:00.000Z",
            "updatedAt": "2025-04-22T00:00:00.000Z"
        },
        "result": [
            {
                "customer": {
                    "id": "e3e8de7c-d0b1-4d46-8c9a-df28e2e62526",
                    "name": "Mateus Gomes da Silva Cardoso",
                    "document": "85251056435",
                    "brithDate": "1997-04-18T00:00:00.000Z",
                    "phoneNumber": "+5561922222222",
                    "email": "mateus@gmail.com",
                    "referenceNumber": "39494944",
                    "certificates": [
                        {
                            "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                            "model": "A1",
                            "expirationDate": "2025-08-23T00:00:00.000Z",
                            "issueDate": "2024-08-23T00:00:00.000Z",
                            "audit": {
                                "createdAt": "2024-08-23T00:00:00.000Z",
                                "updatedAt": "2024-08-23T00:00:00.000Z"
                            }
                        },
                        {
                            "id": "2c28d9ae-0a58-4cf3-be59-4515f172d76e",
                            "model": "A3",
                            "expirationDate": "2026-11-10T00:00:00.000Z",
                            "issueDate": "2024-08-23T00:00:00.000Z",
                            "audit": {
                                "createdAt": "2024-08-23T00:00:00.000Z",
                                "updatedAt": "2024-08-23T00:00:00.000Z"
                            }
                        }
                    ],
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                }
            },
            {
                "customer": {
                    "id": "2673b90e-9b16-45b9-9d65-33b8415dc13b",
                    "name": "Lucas Victor",
                    "document": "20577380001",
                    "brithDate": "1999-01-20T00:00:00.000Z",
                    "phoneNumber": "+556193333333",
                    "email": "lucas@victor.com",
                    "referenceNumber": "43423444",
                    "certificates": [
                        {
                            "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                            "model": "A1",
                            "expirationDate": "2025-08-23T00:00:00.000Z",
                            "issueDate": "2024-08-23T00:00:00.000Z",
                            "audit": {
                                "createdAt": "2024-08-23T00:00:00.000Z",
                                "updatedAt": "2024-08-23T00:00:00.000Z"
                            }
                        },
                        {
                            "id": "2c28d9ae-0a58-4cf3-be59-4515f172d76e",
                            "model": "A3",
                            "expirationDate": "2026-11-10T00:00:00.000Z",
                            "issueDate": "2024-08-23T00:00:00.000Z",
                            "audit": {
                                "createdAt": "2024-08-23T00:00:00.000Z",
                                "updatedAt": "2024-08-23T00:00:00.000Z"
                            }
                        }
                    ],
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                }
            },
            {
                "customer": {
                    "id": "2673b90e-9b16-45b9-9d65-33b8415dc13b",
                    "name": "Bruno Henrique",
                    "document": "37155287458",
                    "brithDate": "2000-01-20T00:00:00.000Z",
                    "phoneNumber": "+556194444444",
                    "email": "bruno@henrique.com",
                    "referenceNumber": "1312345554",
                    "certificates": [
                        {
                            "id": "1f7e4365-6931-47c2-8ee2-66260674fc3b",
                            "model": "A1",
                            "expirationDate": "2025-08-23T00:00:00.000Z",
                            "issueDate": "2024-08-23T00:00:00.000Z",
                            "audit": {
                                "createdAt": "2024-08-23T00:00:00.000Z",
                                "updatedAt": "2024-08-23T00:00:00.000Z"
                            }
                        },
                        {
                            "id": "2c28d9ae-0a58-4cf3-be59-4515f172d76e",
                            "model": "A3",
                            "expirationDate": "2026-11-10T00:00:00.000Z",
                            "issueDate": "2024-08-23T00:00:00.000Z",
                            "audit": {
                                "createdAt": "2024-08-23T00:00:00.000Z",
                                "updatedAt": "2024-08-23T00:00:00.000Z"
                            }
                        }
                    ],
                    "audit": {
                        "createdAt": "2024-08-23T00:00:00.000Z",
                        "updatedAt": "2024-08-23T00:00:00.000Z"
                    }
                }
            }
        ]
    }
}
```

</details>