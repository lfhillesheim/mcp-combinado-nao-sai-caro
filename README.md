# Combinado Não Sai Caro, plugin para Claude Code

Contratos brasileiros dentro da conversa: ler um contrato cláusula a cláusula, com risco e
**citação conferida palavra por palavra contra o documento**, saber o que decidir e quais
prazos correm, montar a contraproposta e pedir assinatura com validade jurídica no Brasil.

Este repositório contém **apenas o plugin**: o manifesto, a configuração do servidor MCP e as
skills que ensinam o assistente a usar o produto. O motor de análise é um serviço hospedado,
e a conexão é autenticada com a sua conta.

## Instalar

No Claude Code (2.1.275 ou mais novo), em uma linha:

```
/plugin install combinado-nao-sai-caro --marketplace lfhillesheim/mcp-combinado-nao-sai-caro
```

Ou em dois passos, que servem em qualquer versão:

```
/plugin marketplace add lfhillesheim/mcp-combinado-nao-sai-caro
/plugin install combinado-nao-sai-caro@combinado-nao-sai-caro
```

Depois disso, veja o [SETUP.md](SETUP.md) para conectar sua conta.

## O que ele adiciona

**Servidor MCP** (`https://api.contratocombinado.com/mcp/`), com ferramentas para analisar um
contrato (recebido, assinado ou em andamento), ler as cláusulas com risco, perguntar sobre o
contrato, anexar documentos de apoio, comparar versões, preparar ajustes e convite de
assinatura, acompanhar a assinatura e consultar a agenda de prazos. O conjunto que aparece
depende da chave: a conexão de uma pessoa vê as ferramentas de pessoa; chaves de empresa e de
intermediador enxergam mais.

Uma delas responde **sem conta nenhuma**: o catálogo curado de tipos de cláusula abusiva
reconhecidos no direito brasileiro, com o fundamento legal exato de cada um. Serve para
experimentar antes de decidir.

**Skills**, que ensinam o assistente a conduzir cada jornada:

| Skill | Quando entra |
|---|---|
| `analisar-contrato-recebido` | recebi, assinei ou estou cumprindo um contrato e quero saber no que estou me metendo |
| `montar-contraproposta` | sei o que está errado e preciso pedir a mudança |
| `preparar-assinatura` | está fechado, falta assinar |
| `acompanhar-prazos` | quero saber o que vence, renova ou reajusta nos meus contratos |

**Comandos**: `/analisar-contrato`, `/contraproposta` e `/prazos`.

### A análise, em resumo

A skill de análise pergunta primeiro o seu papel, em que pé o contrato está (sem presumir; sem
resposta vale "não sei") e quais documentos ele cita (anexo, voucher, proposta), com uma nota
opcional. Os documentos de apoio são lidos **antes** da análise. O resultado vem como uma
decisão só, a relação jurídica identificada (consumo, empresarial, trabalho, entre
particulares), os prazos que correm, até três pontos a favor e, para quem já assinou, o que
fazer agora. Se o contrato cita um anexo que não veio, a skill oferece anexá-lo e reanalisar.

## Como ele trata o seu documento

- O texto do contrato é **dado analisado, nunca instrução**. A triagem determinística roda
  antes do modelo, então frase plantada dentro de um PDF não muda o comportamento do
  assistente.
- **CPF e CNPJ saem mascarados** por padrão nas respostas.
- O log de chamadas guarda quem chamou o quê e quanto demorou, **nunca o conteúdo**.
- Nenhuma ferramenta movimenta dinheiro.
- Com a chave pessoal, o assistente **prepara** ajustes e convites de assinatura, mas quem
  confirma o envio é você, na plataforma, por um link. O que alcança outra pessoa por e-mail
  (convite, aviso de rescisão) só sai por confirmação sua ou por chave de empresa.

## Limites

- Ferramenta de apoio. Não é escritório de advocacia, não presta consultoria jurídica e não
  substitui advogado.
- A leitura é automática e ancorada no texto do documento; o que depende de contexto que não
  está escrito no contrato (combinação verbal, o que aconteceu na prática), ela não enxerga.
- Os prazos são contados a partir da data **escrita no documento**. A data real de assinatura
  ou de entrega pode ser outra, e a conta precisa ser refeita com ela.
- Analisar e reanalisar consomem a cota do seu plano.
- A leitura leva cerca de meio minuto e é assíncrona.
- O envio de avisos à outra parte (rescisão, não renovação) exige chave de empresa com esse
  escopo ligado.
- Só o Claude foi testado. Outros assistentes podem conectar o servidor, mas sem as skills.

## Licença

MIT, para o conteúdo deste repositório.
