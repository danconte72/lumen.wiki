# lista cargos
## GET /cargos/
```json 
   setores = [
          { 
              "nome" :"Lorivaldo Paulek",
              "setor" :"Fisioterapeuta"
          } ,  
          { 
              "nome" :"Ronaldinho Gaúcho",
              "setor" :"Direção"
          } 

];
```






# Cadastrar cargos 

## POST /cargos/cadastrar/{nome}/{setor}
Para o cadastro de um cargo é obrigatório o fornecimento dos parâmetros, casso contrário não é permitido o cadastro.
## parâmetros 
- nome
- setor

```json 
      cadastrar_cargos   = [
          { 
              "nome" :"Lorivaldo Paulek",
              "setor" :"Fisioterapeuta"
          }
]
```

