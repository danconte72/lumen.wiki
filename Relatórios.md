# Emitir os relatórios de localização

## GET /relatorioLocalizacao[/{cidade}][/{bairro}]  
  
Bairro e cidade são facultativos, pode-se ou não passar eles como parâmetros.
 Se não for passado parâmetro nenhum o resultado é um relatório geral, se for passado somente o parâmetro cidade ele gerara um relatório completo da cidade e caso sejam passados todos os parâmetros será um relatório focado ao bairro.


```json 
relatorio_Localizacao = [
    {
        "total": "100",
        "bairro": "Vila paraiso",
        "cidade": "Caçador"
    }
]

```




# Emitir os relatorios de atendimentos

## GET /relatorioAtendimento[/{atendente}]
Para a emissão do relatório não é obrigatório passar o atendente como parâmetro quando isso ocorre o sistema gera um relatório de todos os atendimentos realizados mas casso seja passado o atendente como parâmetro ele gera um relatório somente dos atendimentos relacionados ao atendente 



```json 
      relatorio_Atendimentos   = [
          { 
              "total": "50",
              "atendente": "maurina"
          }
]
```

# Emitir os relatórios de mensagens

## GET /mensagem/relatorio[/{filtros}]

Em apenas um parâmetro será passado um ou mais filtros, seguido do simbolo "&" (*e comercial*). E na lógica será realizada a sua separação.
Se não for passado nenhum filtro como parâmetro, será gerado um relatório com todas as mensagens.

Parâmetro:

- filtros:

1. id &
2. status = E para enviado e N para não enviado &
3. remetente = V para visitante e A para atendente

```json
arrayFiltros = [
    {
        "id": "001",        
        "status": "E",
        "remetente": "A"
    }
]
```