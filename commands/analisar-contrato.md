---
description: Analisa um contrato (recebido, assinado ou em andamento) e devolve uma decisão, os prazos e o que fazer agora
argument-hint: [arquivo, texto colado ou case_id]
---

Use a skill `analisar-contrato-recebido` para analisar o contrato que o usuário indicar a
seguir (arquivo, texto colado, ou um contrato que já está na conta dele).

Antes de chamar a análise, pergunte numa mensagem só: o papel dele no contrato, em que pé
está (ainda não assinou, já assinou, em andamento ou não sabe; sem resposta vale "não
sei") e quais documentos o contrato cita (anexo, voucher, proposta), com uma nota opcional.

Depois da leitura, entregue UMA decisão, os prazos que correm (com a ressalva de que a
conta parte da data escrita no documento), os pontos a favor e os que pesam, cada um com
o trecho citado. Se ele já assinou, termine com o que fazer agora.

Argumentos do usuário: $ARGUMENTS
