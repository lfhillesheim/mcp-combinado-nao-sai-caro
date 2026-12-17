---
name: preparar-assinatura
description: Use quando o contrato está fechado e falta assinar. Cobre preparar o convite de assinatura para a pessoa confirmar, enviar um PDF pronto, e acompanhar quem já assinou e baixar o PDF assinado.
---

# Levar o contrato até a assinatura

Assinatura é a hora em que erro sai caro, porque o que sai daqui chega na caixa de entrada
de outra pessoa e não volta. Trate cada envio como definitivo.

## Quem confirma o envio

Com a chave pessoal (a conexão normal pelo plugin), o assistente **não envia** o convite:
`request_signature` prepara a proposta e devolve um `confirmation_url`. A pessoa confere
destinatários e versão e confirma na plataforma. Enquanto ela não confirmar, nada saiu
(`executed` falso). Diga isso, para ninguém achar que a outra parte já recebeu.

Com a chave de **empresa**, que é a do sistema da empresa e não a de um assistente, o
convite sai na hora, e aí valem os parâmetros `fatores` (cpf, geo, sms ou selfie, além do
código por e-mail), `em_ordem`, `observadores` e `prazo_dias` (de 1 a 60; sem informar, 7).
Nesse caso a confirmação em voz alta, abaixo, é ainda mais importante.

## Antes de preparar, confirme com a pessoa

- **quem** vai receber (nome e e-mail de cada parte) e quais delas assinam de fato:
  testemunha que só consta impressa não recebe convite;
- **qual versão** está sendo assinada, porque a versão selada é imutável;
- que **o link é pessoal** e vence (7 dias, salvo ajuste de prazo).

Falta de e-mail de quem assina é o que mais trava o convite. Peça o e-mail antes de
preparar. Só prepare depois do sim: nunca porque a conversa parecia caminhar para lá.

## Se o contrato já é um PDF pronto

`send_document_for_signature` cria o contrato a partir de um PDF pronto (`conteudo_base64`,
até 15 MB), sem análise e sem IA: é ESTE arquivo que as partes assinam, intacto, com o
carimbo nas posições de `campos`. Os `signatarios` são `[{nome, email, papel?, cpf?,
telefone?}]`. Com a chave pessoal, devolve o `case_id` e uma proposta de convite para a
pessoa confirmar; nada é enviado por essa chamada. Use `idempotency_key` para um retry não
duplicar.

## Acompanhar

`get_signature_status` devolve o pedido mais recente: estado, prazo, cada pessoa e a
selagem (`signature` vem vazio quando ainda não houve pedido). Não consulte de minuto em
minuto: a assinatura depende de outra pessoa abrir um e-mail.

Com a chave de empresa, `resend_signature_invite` reenvia a quem ainda não assinou (link
novo, o anterior deixa de valer) e `cancel_signature_request` cancela o pedido. Com a
chave pessoal, essas duas ferramentas não existem para o assistente.

Quando todos assinaram, a versão é selada com manifesto de evidências e o texto não muda
mais. `get_signed_pdf_link` devolve um link temporário (5 minutos) para baixar o PDF
assinado, e só o endereço: o arquivo não vem na conversa.

## Duas coisas que valem dizer

- **Não reconheceu o convite?** Quem recebe pode encerrar o convite pelo próprio link, e
  quem enviou deixa de poder convidar aquele e-mail. Isso existe porque convite de
  assinatura é vetor clássico de golpe, e a pessoa do outro lado merece essa saída.
- **Assinatura eletrônica tem validade jurídica no Brasil** (MP 2.200-2/2001 e Lei
  14.063/2020) quando as partes aceitam o meio. O manifesto de evidências é o que sustenta
  isso depois. Não prometa mais do que isso, e não chame de certificado ICP-Brasil o que
  não é.
