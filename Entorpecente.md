# Listar Entorpecente
## GET /entorpecentes

```
    entorpecentes = [
        {
            "nome": "Maconha",
        },
        {
            "nome": "metanfetamina",
        },
    ]
```


# Cadastrar Entorpecente
## POST /entorpecente/cadastrar/{nome} 

Para o cadastro de um entorpecente é obrigatório o fornecimento dos parâmetros, caso contrário não é permitido o cadastro.

Parâmetros:

* nome

```
    entorpecente = [
        {
            "nome": "Maconha",
        },
    ]
```