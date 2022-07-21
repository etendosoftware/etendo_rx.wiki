# Async process in Etendo RX

Etendo RX permite el desarrollo de procesos asincrónicos.

## Módulo asyncprocess

Este módulo cuenta con los siguientes endpoints:

### POST /async-process/?process={{process name}}

`process name`: The name of the process to start

This endpoint allows you to start the execution of a process that will be executed later.

> This service requires authentication, for more information follow the guide below: [EtendoRX Auth module](/technical-documentation/etendo-environment/platform/rx-auth)


```
POST /async-process/?process={{process name}} HTTP/1.1
Host: localhost:8099
X-TOKEN: {{token}}
Content-Type: application/json
Content-Length: 2291

{
/// Data needed to execute the process
}

````

Once called the response will be

```
{
   "id": "{{process id}}"
}
```

`process id`: uuid for the process. Is required as reference, to know process status.

### GET /async-process/{{process id}}

`process id`: uuid for the process.



