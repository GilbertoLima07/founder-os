# D-0015 · Conteúdo do Manna e do Atlas como dado versionado, servido pela API

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Proposta |
| Aprovação do Founder | (pendente) |

## Contexto

O Atlas tem 70+ jornadas escritas dentro de um HTML único. O Manna está numa PWA. Pela D-0003 os dois aparecem no app e na web, e parte do conteúdo será paga. Conteúdo pago embutido no pacote do app pode ser extraído por qualquer um.

## Decisão

O HTML original fica em `legado/atlas-original.html`. Um script extrai as jornadas para `conteudo/atlas/*.json` (e o Manna para `conteudo/manna/`), revisáveis no git. O seed carrega esses arquivos nas tabelas de conteúdo; app e web leem pela API, que confere o direito. O progresso fica por conta.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| JSON embutido no app e na web | Conteúdo pago extraível; atualizar exige nova versão |
| CMS externo | Ferramenta e custo novos para um autor só |

## Consequências

- Boas: um conteúdo para app e web; revisão por diff; liberação controlada pelo plano.
- Custos e riscos: script de extração depende da estrutura do HTML (**Não verificado**); o leitor precisa de cache para funcionar sem rede.
