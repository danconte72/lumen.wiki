# Teste AUDIT

Descrição:

Realização do teste AUDIT, onde será processada as respostas para geração do resultado final.

## **Listar por ID**

## GET /listarporid/{id}

Faz a listagem de perguntas e / ou respostas de acordo com a numeração repassada.

Parâmetros:

- id

Resposta de exemplo:

```json
{
    "1" : "1 a 2",
    "2" : "3 a 4",
    "3" : "5 a 6",
    "4" : "7 a 9",
    "5" : "10 ou mais"
}
```

## **Listar Todas as Perguntas**

## GET /listarTodasPerguntas

Realiza a listagem de todas as perguntas, prosseguidas em sequência da sua determinada identificação.

Parâmetros:

- null

Resposta de exemplo:

```json
{
    "1" : "Com que frequencia voce consome bebidas alcoolicas (cerveja, vinho, cacha\u00e7a, etc.)?",
    "2" : "Quantas doses, contendo alcool, voce consome num dia em que normalmente bebe.*",
    "3" : "Com que freq\u00fc\u00eancia que voc\u00ea consome 6 ou mais doses de bebida alco\u00f3lica em uma \u00fanica ocasi\u00e3o?",
    "4" : "Com que freq\u00fc\u00eancia, durante os \u00faltimos doze meses, voc\u00ea percebeu que n\u00e3o conseguia parar de beber uma vez que havia come\u00e7ado?",
    "5" : "Com que freq\u00fc\u00eancia, durante os \u00faltimos doze meses, voc\u00ea deixou de fazer algo ou atender a um compromisso devido ao uso de bebidas alco\u00f3licas?",
    "6" : "Com que freq\u00fc\u00eancia, durante os \u00faltimos doze meses, voc\u00ea precisou de uma primeira dose pela manh\u00e3 para sentir-se melhor depois de uma bebedeira?",
    "7" : "Com que freq\u00fc\u00eancia voc\u00ea sentiu-se culpado ou com remorso depois de beber?",
    "8" : "Com que freq\u00fc\u00eancia, durante os \u00faltimos doze meses, voc\u00ea n\u00e3o conseguiu lembrar-se do que aconteceu na noite anterior porque havia bebido?",
    "9" : "Voc\u00ea ou outra pessoa j\u00e1 se machucou devido a alguma bebedeira sua?",
    "10" : "Algum parente, amigo, m\u00e9dico ou outro profissional de sa\u00fade mostrou-se preocupado com seu modo de beber ou sugeriu que voc\u00ea diminu\u00edsse a quantidade?"
}
```

## **Responder Teste**

## GET /responder/{idPergunta}/{idResposta}

Primeiro passo para realização das respostas do teste.

Parâmetros:

- idPergunta

- idResposta

Resposta de exemplo:

```json
{
    "1,3,5" : "5,6,2"
}
```

## **Responder Todas as Perguntas**

## GET /responderTodas/{arrayPerguntas}/{arrayRespostas}

Repassa todas as perguntas e as suas respectivas respostas.

Parâmetros:

- arrayPerguntas

- arrayRespostas

```json
{
    "1" : "3",
    "2" : "5",
    "3" : "2",
    "4" : "4",
    "5" : "4",
    "6" : "1",
    "7" : "4",
    "8" : "3",
    "9" : "2",
    "10" : "1"
}
```

## **Fazer Cálculo do Resultado do Teste**

## GET /calcular/{arrayPerguntas}/{arrayRespostas}

Realiza o cálculo dos ids das respostas referentes as respectivas perguntas escolhidas para geração do resultado e descrição do mesmo.

Parâmetros:

- arrayPerguntas

- arrayRespostas

```json
{
    "Resultado" : 32,
    "Descricao" : "Seu resultado indica consumo de bebida alcoolica de provavel dependencia."
}
```