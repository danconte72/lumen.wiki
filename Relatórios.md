# Emitir relatórios localização

## GET/relarorio_localizacao[/{cidade}][/{bairro}]  
  
Bairro e cidade são facultativos, pode-se ou não passar eles como parâmetros.
 Se não for passado parâmetro nenhum o resultado é um relatório geral, se for passado somente o parâmetro cidade ele gerara um relatório completo da cidade e caso sejam passados todos os parâmetros será um relatório focado ao bairro.


```json 
relatorios = [
    {
        "total"   : "100",
        "bairro"  : "Vila paraiso",
        "cidade" : "Caçador"
    }
]

```