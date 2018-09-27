# Listar Categoria

## GET /categorias

Lista categorias

```json
Categorias = [
    {
        "nome" : "Álcool"
    },
    {
        "nome" : "Entorpecentes"
    }
];
```

# Cadastrar Categoria

## POST /categoria/cadastrar

Insere uma novo item de categoria

Parâmetros:

* nome

```
Para cadastros com sucesso:
```json
        {
            "status": "Ok.",
        }
  
```
Para falha no cadastro:
```json
        {
            "status": "Falha no cadastro.",
        }
```
