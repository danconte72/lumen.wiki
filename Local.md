# Listar local

## GET /locais

Listar local. 

```json
local = [
    {
        "cidade": "Cacador"
    },
    {
        "bairro": "Municipios"
    }
    {
        "cidade": "Calmon"
    },
    {
        "bairro": "Centro"
    }
];
```

# Cadastrar um local

## POST /local/cadastrar

Adicionar um novo local.

Parâmetros:

* cidade
* bairro

```js
{
    "id": "11111",
    "cidade": "Fraiburgo"
},
{
    "id": "22222"
    "bairro": "Nossa Senhora da Aparecida"
}
```