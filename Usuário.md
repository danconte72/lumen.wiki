# Listar Usuário
## GET /usuarios/

Lista usuário.

```json 
    usuarios = [
    { 
        "id" : "000001",
        "nome" : "volmar",
        "eMail" : "volmar@gmail.com",
        "login" : "volmir",
        "sexo" : "Masculino",
        "telefone" : "49 3567-0000",
        "CPF" : "000.111.222-33",
        "DataNasc" : "24-12-1924"    
    },  
    {
        "id" : "000002",
        "nome" : "guilherme",
        "eMail" : "guilherme@gmail.com",
        "login" : "guilhermino",
        "sexo" : "Masculino",
        "telefone" : "49 3567-1111",
        "CPF" : "012.345.678-90",
        "DataNasc" : "05-10-1998"
    } 
];
```
# Cadastrar Usuário

## POST /usuario/cadastrar

Adiciona um novo usuário.

Parâmetros:

* nome
* eMail
* login
* senha
* sexo
* telefone
* CPF
* dataNasc

Para cadastros realizados com sucesso:

    {
        "id": "1"
    }


