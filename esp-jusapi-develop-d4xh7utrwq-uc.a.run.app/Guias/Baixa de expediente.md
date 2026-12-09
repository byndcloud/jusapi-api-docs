# Baixa de expediente ao protocolar

Use este recurso quando o protocolo deve **responder a um expediente (prazo)** do processo. Os campos são opcionais: quem não os envia continua com o comportamento de sempre.

## Como pedir

No corpo de `POST /solicitacoes`:

```json
{
  "expediente": {
    "respondeExpediente": true,
    "referencia": ["57", "60"]
  }
}
```

| Campo | Tipo | O que faz |
|---|---|---|
| `expediente.respondeExpediente` | booleano, padrão `false` | O protocolo responde a um expediente. |
| `expediente.referencia` | lista de textos | Identificadores dos prazos a baixar. Informar a lista equivale a `respondeExpediente=true`. Lista vazia equivale a não informar. |

Observações:

- `referencia` é sempre uma **lista** de textos; um texto avulso é rejeitado (400).
- O identificador é o mesmo que o Legis devolve na lista do erro. No eproc é o número do evento (o "n" de "Ref. Evento n").
- O campo antigo `checkExpedientes=true` (anexos) continua valendo e equivale a `respondeExpediente=true`.
- Nenhum robô toma ciência de intimação.

## O que acontece em cada sistema

| Sistema | Sem `respondeExpediente` | Com `respondeExpediente=true` |
|---|---|---|
| eproc | Nenhum prazo é marcado: o prazo continua aberto e o protocolo segue. | Sem `referencia` e com **1** prazo aberto: baixa esse prazo. Com **2 ou mais** e sem `referencia`: nada é protocolado e o erro `EXPEDIENTE_MULTIPLO_ERROR` devolve a lista. Com `referencia`: baixa só os prazos indicados; se algum não estiver aberto, nada é protocolado e o erro `EXPEDIENTE_REFERENCIA_NAO_ENCONTRADA_ERROR` devolve a lista atual. Sem prazo aberto: protocola e avisa. |
| PJe (TJ e TRF) | Comportamento anterior. | Vincula o protocolo ao expediente indicado; com vários e sem `referencia`, devolve `EXPEDIENTE_MULTIPLO_ERROR`. |
| PJe (TRT) | Comportamento anterior. | Não há lista de expedientes: o protocolo segue e o aviso `EXPEDIENTE_TRT_SEM_LISTA` vem na mensagem. |
| Demais sistemas (e-SAJ, Projudi etc.) | Comportamento anterior. | Os campos são aceitos e ignorados. |

## Erro com a lista de prazos

Quando há mais de um prazo e a solicitação não disse qual baixar (ou a referência não existe), **nada é protocolado** e o retorno enviado à `urlWebhook` traz a lista:

```json
{
  "IdCompromisso": 0,
  "IdBeyondCloud": "abc123",
  "DataProtocolo": "2026-12-09T19:00:00.000Z",
  "LinkDocumento": null,
  "IsSucesso": false,
  "Mensagem": "Há 2 prazos em aberto e a solicitação não informou qual baixar. Nada foi protocolado.",
  "CodigoErro": "EXPEDIENTE_MULTIPLO_ERROR",
  "Expedientes": [
    { "identificador": "38", "tipo": "Intimação Eletrônica - Prazo", "data": "09/12/2026 10:00:00", "prazoFinal": "" },
    { "identificador": "37", "tipo": "Intimação Eletrônica - Prazo", "data": "09/12/2026 10:00:00", "prazoFinal": "" }
  ]
}
```

`CodigoErro` e `Expedientes` só existem nesses erros; os demais retornos não mudam. O campo que o sistema do tribunal não mostra vai vazio (no eproc, `prazoFinal`).

Para continuar, **envie uma nova solicitação** com o `identificador` escolhido em `expediente.referencia`. Editar e reprocessar a solicitação com erro não é suportado.

## Avisos

Os avisos vêm na `Mensagem` no formato `[CODIGO] texto` e **não alteram `IsSucesso`**.

| Código | Quando |
|---|---|
| `EXPEDIENTE_NAO_ENCONTRADO` | Pediu a baixa, mas não há prazo aberto. O protocolo é feito. |
| `EXPEDIENTE_TRT_SEM_LISTA` | PJe TRT: o sistema não lista expedientes. |
| `EXPEDIENTE_PENDENTE_CIENCIA` | PJe TJ/TRF: expediente aguardando ciência (o robô não toma ciência). |
| `EXPEDIENTE_REFERENCIA_IGNORADA` | A referência foi ignorada porque o destino não tem baixa. |
