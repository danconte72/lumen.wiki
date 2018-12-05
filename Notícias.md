# Listar as Notícias
## GET /feed/listar

Listar as noticias.

```json

    noticias = [
        {
            "titulo": "A maconha na atualidade",
            "corpo": "uma droga comum entre os jovens ... ",     
            "categoria" : [
                    {
                 "nome": "maconha"   
                    },
                    {
                  "nome": "cocaína"      
                    }
            ],
            "autor":"jode"    
        },
    ]

# Cadastrar nova Notícia
## POST /cadastrar/noticia

Para o cadastro de um nova noticia é obrigatório o fornecimento dos parâmetros, casso contrário não é permitido o cadastro.

Parâmetros: 
- titulo
- corpo
- categoria
-

```json 
      cadastrar_nova_noticia  = [
          { 
              "titulo": "Cocaína faz mal",
              "corpo": "uma drogra que causa um grande estrago...",
              "categoria": [
                    {
                 "nome": "cocaína"   
                    },
                    {
                  "nome": "cocaína"      
                    }
            ],
            "autor":"AZInformatica"    
        },
    ]


