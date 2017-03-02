## Create An Account

HTTP Request Method: POST

Endpoint: /api/account

Headers: Content-Type: application/json

Data: 

`
{
  "username": "troy",
  "email": "troy1@example.com",
  "password": "my_secret"
}
`

Example (cURL)

```
curl -X POST -H "Content-Type: application/json" -H "Cache-Control: no-cache" -d '{
  "username": "troy",
  "email": "troy1@example.com",
  "password": "my_secret"
}' "http://localhost:4000/api/account
```

## Login An Account

HTTP Request Method: GET

## Create A Reminder

HTTP Request Method: POST

## Get All Reminders

HTTP Request Method: GET

## Get A Reminder (not implemented)

HTTP Request Method: GET

## Delete A Reminder (not implemented)

HTTP Request Method: DELETE

## Tag A Reminder (not implemented)

HTTP Request Method: POST