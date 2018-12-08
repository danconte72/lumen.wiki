# Listar os Visitantes

## GET /visitantes
Listar os Visitantes.

```json
     $visitantes = [
            {
                "id": "01",
                "nome": "Andrei Maurina",
                "telefone": "3567",
                "idade": "19",
                "uuid": "007"
            },
            {
                "id": "02",
                "nome": "Guilherme",
                "telefone": "3563",
                "idade": "20",
                "uuid": "024"
            }
        ];
        return $visitantes;
```

# Cadastrar um Visitante

## POST /visitante/cadastrar/[/{nome}/{telefone}/{sexo}/{idade}/{Local}]
Cadastrar visitante.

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

