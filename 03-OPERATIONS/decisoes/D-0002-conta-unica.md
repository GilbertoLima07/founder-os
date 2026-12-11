# D-0002 · Uma conta HolyFlow para todos os produtos

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | Chief of Staff, a partir da conversa com o Founder |
| Status | Aceita |
| Aprovação do Founder | 2026-12-11, respondendo "Sim" a cada ponto |

## Contexto

O Founder não quer que os clientes criem vários acessos; quer centralizar o controle.

## Decisão

Uma conta por pessoa (Supabase Auth como fonte única de login), válida em todos os mundos, no app e na web. A API .NET valida o JWT do Supabase.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Login próprio por app | Seis bases de usuários e seis fluxos de senha. |

## Consequências

- Boas: um login, um painel de controle, venda cruzada natural.
- Custos e riscos: migrar o login atual do DoxaFlow e do HopeFlow.
