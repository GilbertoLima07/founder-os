# D-0008 · Login direto no Supabase Auth; API valida o JWT do Supabase e não emite token

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Proposta |
| Aprovação do Founder | (pendente) |

## Contexto

D-0002 definiu o Supabase Auth como fonte única de login. Hoje o app manda a senha para a API, que entra no Supabase e emite um JWT próprio HS256 de 24 h com `tenant_id`, `role` e `plano` congelados no token, em três lugares (`AuthController.cs:245`, `ConvitesController.cs:230`, `HopeFlowAuthController.cs:227`). Não há refresh nem revogação, e a pessoa só pode ter uma igreja no token.

## Decisão

App e web entram direto no Supabase Auth (`supabase-js`) e mandam o access token do Supabase à API. A API valida assinatura pelas chaves públicas (JWKS) do projeto, emissor, audiência `authenticated` e validade. O token identifica só a pessoa (`sub`); igreja, papéis e direitos vêm do `ContextoAcesso` (D-0009, D-0010). Os três emissores de token e os endpoints de login/registro da API são removidos. Exclusão de conta no app via `DELETE /v1/me`.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Manter o token próprio da API | Duplica o Auth, sem refresh, plano e papel desatualizados no token |
| Colocar igrejas e papéis no JWT por gancho de token do Supabase | Fica velho por até 1 h depois de remover alguém ou mudar plano; token cresce com várias igrejas |

## Consequências

- Boas: um login para app e web; renovação de sessão nativa; a API deixa de tocar em senha; revogação de acesso imediata (vem do banco).
- Custos e riscos: reescrever o `authStore` do app; a sessão do Supabase pode passar do limite do armazenamento seguro do Expo (usar sessão cifrada, validar num teste curto); usuários antigos precisam ser importados ou redefinir senha.
