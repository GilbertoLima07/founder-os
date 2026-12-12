# D-0009 · "Espaço" (igreja ou pessoal) como unidade de isolamento; igreja ativa validada por vínculo

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Aceita |
| Aprovação do Founder | 2026-12-12, no chat do canal, 11h03 de Brasília: "Aprovo as quatro" (resposta à pergunta do HQ `ev-20261212-0010` sobre D-0007, D-0009, D-0010 e D-0013) |

## Contexto

D-0004 exige que uma assinatura pertença a uma igreja **ou** a uma pessoa e que um músico toque em várias igrejas. Hoje o vínculo pessoa-igreja está em quatro tabelas e `musicos.id` é o próprio id do usuário (uma igreja por pessoa). A regra inviolável 3 manda validar o `igreja_id` contra o JWT, mas com várias igrejas por pessoa o JWT não carrega a igreja (D-0008).

## Decisão

1. Tabela `espacos` com `tipo` `igreja` ou `pessoal`. Toda conta ganha um espaço pessoal no cadastro. Toda linha de negócio tem `espaco_id`.
2. Vínculo único em `membros_espaco (espaco_id, conta_id, status)` e papéis em `papeis_membro`. O mapa papel → módulo fica numa constante da API.
3. O app envia `X-Igreja-Id`; a API só aceita se o `sub` do JWT tiver vínculo ativo com o espaço. `igreja_id` vindo do corpo ou da URL nunca autoriza nada.
4. A regra inviolável 3 passa a ter este texto (ver `02-PRODUCTS/holyflow/arquitetura-alvo.md`, seção 11).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Colunas `igreja_id` ou `conta_id` em cada tabela (dono polimórfico) | Duas regras de isolamento em todo endpoint; dobra a chance de erro |
| Só assinatura de igreja e músico avulso como "igreja de um" | Mistura conceitos e confunde a tela "Minha igreja" |

## Consequências

- Boas: uma regra de isolamento só; pessoa em várias igrejas; assinatura de pessoa e de igreja com o mesmo código.
- Custos e riscos: migração dos dados antigos para o novo vínculo; muda o texto de uma regra inviolável; uma consulta extra por requisição (cache de 60 s).
