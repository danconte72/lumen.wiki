# Listar Mensagens

## GET /chat/{protocolo}/mensagens
Lista as mensagens.

Parametros:

* protocólo: número do protocólo de atendimento.

```json
Mensagens = [
    {
        "texto": "bom dia, tudo bem?",
        "data": "22/09/2018",
        "hora": "10:11",
        "remetente": "V",
        "status": "E"
    },
    {
        "texto": "bom dia, tudo e você?",
        "data": "22/09/2018",
        "hora": "10:12",
        "remetente": "A",
        "status": "E"
    },
]

```
# Enviar Mensagens

## POST /chat/{protocolo}/mensagens
Enviar mensagens.

Parametros:

* texto,
* data,
* hora,
* remetente: V para visitante e A para atendente,
* status: E para enviado e N para não enviado.
```json
Mensagens = [
    {
        "texto": "bom dia, tudo bem?",
        "data": "22/09/2018",
        "hora": "10:11",
        "remetente": "V",
        "status": "E"
    }
]

```
Para mensagens enviadas com sucesso:
```json
    [
        {
            "status": "Ok.",
        }
    ]
```
Para mensagens com falha no envio:
```json
    [
        {
            "status": "Falha no envio.",
        }
    ]
```
# Cadastrar um Visitante

## POST /visitantes
Cadastra visitante.
3
Parametros:

* nome,
* telefone,
* sexo,
* idade,
* idlocal

```json
[
    {
        "uuId": "1"
    }
]
```
# Criar novo chat

## POST /chat
Inicia um chat.

Parametros:

* uuId

```json
[
    {
        "protocolo": "p1"
    }
]
```
# Inserir um atendente

## GET /chat/{protocolo}/atendente
Direciona um atendente ao chat.

Parametros:

* protocolo

```json
[
    {
        "id": "26"
    }
]
```
# Finalizar chat

## GET /chat/{protocolo}/finalizar
Finaliza um chat.

Parametros:

* protocolo

```json
[
    {
        "status": "Encerrado"
    }
]
```


