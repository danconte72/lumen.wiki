# Emitir relatório de mensagens
## GET /mensagem/relatorio[/{filtros}]

Em apenas um parâmetro será passado um ou mais filtros, seguido do simbolo "&" (*e comercial*). E na lógica será realizada a sua separação.
Se não for passado nenhum filtro como parâmetro, será gerado um relatório com todas as mensagens.

Parâmetro:

- filtros:

1. id; &
2. status: E para enviado e N para não enviado; &
3. remetente: V para visitante e A para atendente.

```json
relatorio = [
    {
        "id" : "001",        
        "status" : "E",
        "remetente" : "A"
    }
]
```