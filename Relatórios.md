# Emitir relatórios localização

## GET/relatorio_localizacao[/{cidade}][/{bairro}]  
  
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




# Emitir relatorios atendimentos

## GET/relatorio_atendimento[/{atendente}]
Para a emissão do relatório não é obrigatório passar o atendente como parâmetro quando isso ocorre o sistema gera um relatório de todos os atendimentos realizados mas casso seja passado o atendente como parâmetro ele gera um relatório somente dos atendimentos relacionados ao atendente 



```json 
      relatorio_Atendimentos   = [
          { 
              "total" : "50",
              "atendente" : "maurina"
          }
]
```

# Emitir Relatórios de mensagens enviadas
## GET/relatorio_mensagem[/{status}][/{remetente}][/{IdUsuario}]

Parâmetros:

- IdUsuario
- status: E para enviado e N para não enviado.
- remetente: V para visitante e A para atendente.

```json
relatorio_mensagem = [
    {
        "IdUsuario" : "001",        
        "status" : "E",
        "remetente" : "A"
    }
]
```
