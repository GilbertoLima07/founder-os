# D-0010 · Direitos de acesso numa tabela própria, servidos ao app por `/v1/me`

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Aceita |
| Aprovação do Founder | 2026-12-12, no chat do canal, 11h03 de Brasília: "Aprovo as quatro" (resposta à pergunta do HQ `ev-20261212-0010` sobre D-0007, D-0009, D-0010 e D-0013) |

## Contexto

Hoje o acesso é uma coluna `igrejas.plano` com padrão `'pro'` (`schema_v9.sql:19`), copiada para o JWT. D-0003 quer módulos mostrados pelo que a igreja contratou e pelo papel; D-0005 quer cadeado só para admin, sem preço no app.

## Decisão

- Catálogo `modulos` (com `status` para desligar um módulo sem nova versão e `disponivel_ios/android/web`), `planos`, `plano_modulos` (com limites), `assinaturas` (de um espaço) e **`direitos`** (espaço, módulo, origem, limites, validade).
- `direitos` é recalculada por função do banco sempre que uma assinatura muda (webhook, trial, cortesia). A API decide acesso **só** por `direitos` + vínculo + papel + status do módulo.
- `GET /v1/me` devolve, por espaço, os módulos com estado `liberado`, `bloqueado` (só para admin/dono, com o texto "disponível no plano X", sem preço) ou `manutencao`; o que a pessoa não pode ver não vem. Cada endpoint confere de novo com `[RequerModulo]`.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Calcular acesso direto de `assinaturas` + `plano_modulos` a cada chamada | Cortesias, trials e carência viram exceções espalhadas no código |
| Plano no JWT | Fica velho; foi o que levou ao "todo mundo é pro" |
| Serviço de feature flags externo | Custo e dependência nova sem necessidade |

## Consequências

- Boas: uma fonte de verdade; cortesia e trial sem código novo; um módulo pode ser desligado em produção.
- Custos e riscos: a função de recálculo precisa de testes (é onde mora o dinheiro); app precisa recarregar `/v1/me` nos momentos certos.
