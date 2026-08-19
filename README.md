# Combinado Não Sai Caro, plugin para Claude Code

Contratos brasileiros dentro da conversa: ler um contrato recebido cláusula a cláusula,
com risco e **citação conferida palavra por palavra contra o documento**, montar a
contraproposta e pedir assinatura com validade jurídica no Brasil.

Este repositório contém **apenas o plugin**: o manifesto, a configuração do servidor MCP
e as skills que ensinam o assistente a usar o produto. O motor de análise é um serviço
hospedado, e a conexão é autenticada com a sua conta.

## Instalar

```
/plugin marketplace add lfhillesheim/mcp-combinado-nao-sai-caro
/plugin install combinado-nao-sai-caro
```

Depois disso, veja o [SETUP.md](SETUP.md) para conectar sua conta.

## O que ele adiciona

**Servidor MCP** (`https://api.contratocombinado.com/mcp/`), com ferramentas para criar
contrato a partir de uma descrição em português, analisar um contrato recebido, ler as
cláusulas com risco, perguntar sobre o contrato, comparar versões, abrir rodada de
ajustes, pedir assinatura e anexar documentos de apoio.

Uma delas responde **sem conta nenhuma**: o catálogo curado de tipos de cláusula abusiva
reconhecidos no direito brasileiro, com o fundamento legal exato de cada um. Serve para
experimentar antes de decidir.

**Skills**, que ensinam o assistente a conduzir cada jornada:

| Skill | Quando entra |
|---|---|
| `analisar-contrato-recebido` | recebi um contrato e quero saber no que estou me metendo |
| `montar-contraproposta` | sei o que está errado e preciso pedir a mudança |
| `preparar-assinatura` | está fechado, falta assinar |

**Comandos**: `/analisar-contrato` e `/contraproposta`.

## Como ele trata o seu documento

- O texto do contrato é **dado analisado, nunca instrução**. A triagem determinística roda
  antes do modelo, então frase plantada dentro de um PDF não muda o comportamento do
  assistente.
- **CPF e CNPJ saem mascarados** por padrão nas respostas.
- O log de chamadas guarda quem chamou o quê e quanto demorou, **nunca o conteúdo**.
- Nenhuma ferramenta movimenta dinheiro.

## Limites

Ferramenta de apoio. Não é escritório de advocacia, não presta consultoria jurídica e não
substitui advogado. A leitura é automática e ancorada no texto do documento; o que depende
de contexto que não está escrito no contrato, ela não enxerga.

## Licença

MIT, para o conteúdo deste repositório.
