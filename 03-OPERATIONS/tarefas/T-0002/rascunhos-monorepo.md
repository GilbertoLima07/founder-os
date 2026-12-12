# T-0002 · Semana 1 · Rascunhos do monorepo `holyflow` (S1-07 e S1-08)

Rascunhos em texto, preparados no turno de 12/12/2026 a partir da D-0006 (aceita) e da seção 6 de `02-PRODUCTS/holyflow/arquitetura-alvo.md`. Nada foi criado, instalado ou rodado. Uso: a sessão com o Founder presente parte daqui; o `devops-release-engineer` ajusta, o `tech-lead` revisa.

O turno não tem acesso ao `louveflow-pro` (a sessão só alcança o `founder-os`). Por isso as versões e os nomes de scripts abaixo são **Não verificado** até alguém abrir os `package.json` atuais.

## 1. O que entra e o que fica de fora

| Origem | Vai para | Fica de fora |
|---|---|---|
| `louveflow-pro/backend/DoxaFlow.API` | `apps/api` | — |
| `louveflow-pro/mobile/` | `apps/mobile` | `node_modules/`, builds locais |
| `louveflow-pro` (raiz) | nada | `index.*`, `database.js` (Firebase legado), zips, `temp_restore/`, `unzipped_stable/`, `radar_soul_e2e.js`, `ANTIGRAVITY_PROMPT.md` |
| `louveflow-pro/doxaflow-landing/` | avaliar para `apps/site` | até o Founder decidir |
| `holyflow-landing` | `apps/site` | — |
| Publicação do Manna (`dpl_D3f1zyZVB63MCBEtmYrCFdN8Ca3S`) | `apps/web` (S1-09) | valores das variáveis de ambiente |
| Atlas (pasta do projeto no Claude Duet) | `legado/atlas-original.html` (S1-10) | — |

Antes do primeiro commit: gitleaks no diretório novo, com zero achados.

## 2. `package.json` da raiz (workspaces do npm)

```json
{
  "name": "holyflow",
  "private": true,
  "workspaces": ["apps/mobile", "apps/web", "packages/*"],
  "scripts": {
    "typecheck": "npm run typecheck --workspaces --if-present",
    "build": "npm run build --workspaces --if-present"
  }
}
```

- `apps/api` fica fora dos workspaces: tem a própria solução .NET.
- `apps/site` é HTML estático, sem `package.json`.
- Cada workspace mantém as versões que já usa hoje. **Não verificado:** se o `mobile/` tem lockfile; se não tiver, fixar as versões exatas antes do `npm install`.
- Expo em workspace exige conferir a resolução de módulos (Metro) no primeiro build (risco já registrado na D-0006).

## 3. CI (`.github/workflows/`)

Um arquivo por área, com filtro por pasta. Rascunho do `segredos.yml`, que roda em todo push e PR:

```yaml
name: segredos
on: [push, pull_request]
jobs:
  gitleaks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

**Não verificado:** se a ação do gitleaks pede licença para este tipo de conta. Se pedir, rodar o binário do gitleaks num passo comum em vez da ação.

Rascunho do `mobile.yml` e do `web.yml` (mesma forma, muda a pasta):

```yaml
name: mobile
on:
  pull_request:
    paths: ["apps/mobile/**", "packages/**"]
jobs:
  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run typecheck --workspace apps/mobile
```

`api.yml`: `dotnet build` e `dotnet test` em `apps/api`, com filtro `apps/api/**`.

## 4. Novo `AGENTS.md` (substitui o `mobile/AGENTS.md`)

O atual manda ler a documentação do Expo v56, mas o código usa `"expo": "~54.0.0"`. Rascunho:

```md
# HolyFlow · instruções para agentes

- Monorepo: apps/api (.NET 8), apps/mobile (Expo SDK 54), apps/web (Next.js), apps/site (HTML), packages/contrato, packages/marca, supabase/.
- Expo: use a documentação do SDK 54, a versão em apps/mobile/package.json. Não atualize o SDK sem tarefa aprovada (B1 está na v1.1).
- Nunca versione chave, token ou .env. O gitleaks roda em todo PR e bloqueia o merge.
- Dependências: só as versões travadas no lockfile. Instalar ou atualizar pacote precisa de aprovação do Founder.
- Fora do build da v1: IA, Hope, Soul, Radar, Check-in e HopeFlowAuth.
```

## 5. Ordem na sessão com o Founder

1. Founder cria o repositório privado `holyflow`.
2. gitleaks no histórico completo do `louveflow-pro` (clone completo, fora do repositório novo) → relatório para o security.
3. Cópia do código vivo pela tabela da seção 1 → gitleaks no diretório → primeiro commit num ramo.
4. `npm install` das versões travadas → typecheck → log.
5. CI da seção 3 → log verde.
6. Tech Lead revisa, QA verifica, Founder aprova o merge.
