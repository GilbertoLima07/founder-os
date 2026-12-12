# D-0006 · Monorepo novo `holyflow`, sem o histórico do `louveflow-pro`

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Aceita |
| Aprovação do Founder | 2026-12-12, "aprovado" no HQ (D3 da semana 1 da T-0002, `aprovacoes/ev-20261211-0020`) |

## Contexto

O código está em dois repositórios privados (`louveflow-pro`, `holyflow-landing`), o Manna só existe na publicação da Vercel e o Atlas é um HTML solto. O `louveflow-pro` tem um commit só, carrega um app Firebase legado, zips, e versiona a chave secreta do Supabase (`radar_soul_e2e.js:4`) e a chave do Gemini (`ANTIGRAVITY_PROMPT.md:16`). Com D-0003, app, web e API passam a compartilhar contrato (`/v1/me`, módulos, direitos).

## Decisão

Criar o repositório privado `holyflow` com `apps/api` (.NET 8), `apps/mobile` (Expo), `apps/web` (Next.js), `apps/site` (HTML), `packages/contrato` (tipos gerados do OpenAPI), `packages/marca`, `supabase/migrations`, `supabase/seed`, `conteudo/`, `legado/`. Só workspaces do npm, sem Turborepo/Nx. O código vivo é copiado sem histórico; os repositórios antigos são arquivados depois.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Continuar no `louveflow-pro` e acrescentar a web | Carrega segredos no histórico, o app Firebase legado e o nome antigo |
| Um repositório por app | Mudança de contrato vira PRs coordenados em 3 repositórios; mais contexto para os agentes |
| Monorepo com Turborepo/Nx | Ferramenta nova sem ganho real para 4 apps e um founder solo |

## Consequências

- Boas: um contexto para os agentes; contrato API ↔ clientes num PR só; CI único com varredura de segredos.
- Custos e riscos: configurar Vercel, Railway e EAS apontando para subpastas; Expo em workspace exige conferir a resolução de módulos no primeiro build. Revogar as chaves continua obrigatório.
