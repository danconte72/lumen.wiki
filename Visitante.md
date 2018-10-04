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
     $visitante = [
            [
                "id"=> "01",
                "nome"=> "Andrei Maurina",
                "telefone"=> "3567",
                "idade"=> "19",
                "uuid"=> "007"
            ],
            [
                "id"=> "02",
                "nome"=> "Guilherme",
                "telefone"=> "3563",
                "idade"=> "20",
                "uuid"=> "024"
            ]
        ];
        return $visitante;
```


