# Conectar sua conta

O plugin traz o servidor configurado; falta autorizar o acesso à sua conta.

## 1. Instale o plugin

```
/plugin marketplace add lfhillesheim/mcp-combinado-nao-sai-caro
/plugin install combinado-nao-sai-caro
```

## 2. Autorize

Na primeira ferramenta que precisa da sua conta, o Claude mostra o cartão de conexão.
Aperto de mão, catálogo de ferramentas e o catálogo de cláusulas abusivas funcionam
**antes** disso, sem conta: dá para experimentar primeiro.

Ao autorizar, você cai numa página nossa que pede a **chave pessoal** da sua conta. Ela
começa com `cnsc_uk_` e sai em [contratocombinado.com](https://contratocombinado.com),
em Conta, seção "Assistentes de IA (MCP)".

Uma chave ativa por conta: gerar uma nova revoga a anterior, e revogar a chave derruba
todos os acessos concedidos a partir dela.

## 3. Confira

Peça ao Claude:

```
Liste meus contratos no Combinado.
```

Se responder a lista (ou "nenhum contrato ainda"), está conectado.

## Sem plugin, como conector

Você também pode adicionar o servidor direto, sem este repositório:

- **Claude (web e desktop)**: Configurações, Conectores, Adicionar conector personalizado,
  e cole `https://api.contratocombinado.com/mcp/`.
- **Claude Code**: `claude mcp add --transport http combinado https://api.contratocombinado.com/mcp/`
  (a conexão pede a chave `cnsc_uk_` no primeiro uso; também dá para passar `--header "Authorization: Bearer cnsc_uk_SUACHAVE"`)

Nesse caminho você fica sem as skills e sem os comandos, só com as ferramentas.

## Problemas comuns

**"Cliente desconhecido" ou a autorização não abre.** A conexão usa OAuth 2.1 com PKCE.
Se o seu cliente guardou um registro antigo, remova o conector e adicione de novo.

**A chave não é aceita.** Confira se ela começa com `cnsc_uk_` e se não foi revogada por
uma chave mais nova. Gere outra em Conta se precisar.

**Nada aparece depois de mandar analisar.** A leitura é assíncrona e leva cerca de meio
minuto. Peça o estado do contrato depois disso.

**Suporte**: contato@contratocombinado.com.br
