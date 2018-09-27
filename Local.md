# Listar local

## GET /local

Lista local. 

```json
local = [
    {
        "cidade" : "cacador"
    },
    {
        "bairro" : "Municipios"
    }
    {
        "cidade" : "calmon"
    },
    {
        "bairro" : "centro"
    }
];
```

# cadastrar Local

## POST /local/cadastrar

Adiciona um novo local.

Parâmetros:

* cidade
* bairro

```json
{
    "id": "11111"
},
{
    "id" : "22222"
}
```