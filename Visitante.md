# Cadastrar um Visitante

## POST /cadastrarVisitante[/{nome}/{telefone}/{sexo}/{idade}/{Local}]
Cadastra visitante.

Parâmetros:

* nome
* telefone
* sexo
* idade
* idlocal

```json
    {
        "idVisitante": "1"
    }
```

# Listar Visitante

## GET /visitante
Lista os Visitantes.

```json
    [
       "id"=> "01",
       "nome"=> "Andrei Maurina",
       "telefone"=> "3567",
       "idade"=> "19",
       "uuid"=> "007"
    ]
```


