# T-0002 · Semana 1 (14 a 20/12/2026)

Quebra do Tech Lead (proposta), feita no turno de 11/12/2026 depois da aprovação da T-0002 no HQ.

**Portão G0 (20/12):** as duas chaves revogadas (com prints), backup baixado (com tamanho e hash) ou registrado como impossível, relatório do gitleaks e o `mannaflow-web` congelado.

| Id | O que é | Responsável | h | Depende de | Precisa do Founder? | Pronto quando (evidência) |
|---|---|---|---|---|---|---|
| S1-01 | Revogar a chave do Gemini e ver o uso e a cobrança dela no período | Founder | 0,5 | — | Credenciais | Print da chave revogada e da tela de uso |
| S1-02 | Revogar a chave secreta do Supabase (`radar_soul_e2e.js:4`) | Founder | 0,5 | — | Credenciais | Print. **Não verificado:** se o painel deixa revogar com o projeto pausado |
| S1-03 | Baixar o backup do banco e do Storage do projeto pausado | Founder | 1,5 | S1-02 | Banco de produção (se precisar restaurar) | Arquivo com tamanho e sha256, ou registro de "impossível" |
| S1-04 | Congelar o `mannaflow-web`: desligar a publicação automática | Founder | 0,5 | — | Publicar | Print da configuração |
| S1-05 | Rodar o gitleaks em todo o histórico, num clone separado | devops + security | 1 | D3 | Dependências (instalar o gitleaks) | Relatório. Tudo o que aparecer volta para S1-01/02 |
| S1-06 | Abrir as contas da Apple e da Google no tipo escolhido | Founder | 1 | D2 | Custos (valor **Não verificado**) | Prints dos cadastros enviados |
| S1-07 | Montar o monorepo `holyflow` (D-0006) e copiar o código vivo sem os arquivos com segredo nem o legado Firebase | devops | 3 | D3 | Escopo, Dependências, Publicar (push) | Árvore de pastas, typecheck rodado, gitleaks zerado no ramo |
| S1-08 | CI com build, typecheck e gitleaks; corrigir o `mobile/AGENTS.md` | devops | 1 | S1-07 | Publicar (merge) | Log do CI verde |
| S1-09 | Baixar os 38 arquivos do Manna (`dpl_D3f1zyZVB63MCBEtmYrCFdN8Ca3S`) para `apps/web`, listando só os nomes das variáveis | devops | 1 | S1-07 | — (leitura) | Lista dos arquivos; conferir se o lockfile está entre eles |
| S1-10 | Cópia fiel do Atlas em `legado/atlas-original.html` | devops (Founder indica onde está) | 1 | S1-07 | — | Commit no ramo com o sha256 do arquivo |

**Total: 11 h.** Contenção 4 · contas 1 · monorepo 4 · Manna 1 · Atlas 1.

## O que os agentes podem fazer sem esperar o Founder

- Montar a lista do que copiar e do que fica de fora (`ANTIGRAVITY_PROMPT.md`, `radar_soul_e2e.js`, `temp_restore/`, `unzipped_stable/`, o zip, os arquivos do Firebase).
- Rascunhar em texto o `package.json` dos workspaces, o YAML do CI e o novo `AGENTS.md`.
- Ler, sem baixar variáveis, a lista de arquivos da publicação do Manna e o `lib/supabase.ts`, para descobrir de qual projeto ele lê.
- Escrever o passo a passo do Founder para revogar as chaves e baixar o backup.
- Preparar o checklist de evidências do G0.

## Decisões do Founder para a semana começar

**D1. Você revoga as duas chaves até 15/12?** (a) Sim, as duas agora. (b) Só a do Gemini; a do Supabase só se o projeto for religado. Recomendação: **(a)**. Se o painel não deixar revogar com o projeto pausado, a revogação vira o primeiro passo ao religar o projeto.

**D2. As contas das lojas são de pessoa física ou de empresa?** (a) Pessoa física. (b) Empresa (CNPJ + D-U-N-S, até 30 dias). Recomendação: **(a)**, a não ser que o CNPJ já exista (**Não verificado**). O calendário já supõe a conta pessoal, com 14 dias de teste fechado na Play.

**D3. O que você aprova para o monorepo?** (a) Aprovo a D-0006, crio o repositório privado `holyflow` e autorizo push em ramos, `npm install` só das versões já travadas e a instalação do gitleaks. (b) Só a D-0006 e o repositório. (c) Adiar. Recomendação: **(a)**. Sem isso, S1-05, S1-07 e S1-08 param. As D-0007 a D-0015 continuam como "Proposta".

**D4. Como fica o backup?** (a) Baixar pelo painel. Se exigir restaurar: revogar as chaves, restaurar, baixar e pausar de novo. (b) Registrar como impossível. Recomendação: **(a)**. A janela para baixar tem prazo (data da pausa **Não verificado**).

## Pendências

- Onde está o HTML do Atlas (o Founder ainda não informou).
- **Não verificado:** a data da pausa do Supabase, o plano da Vercel do `mannaflow-web` (o Hobby não permite uso comercial), se existe CNPJ e o acesso do devops ao GitHub para o clone completo.
- O gitleaks precisa de um clone completo do `louveflow-pro` (a cópia usada nesta quebra é rasa).
- O `mobile/AGENTS.md` manda ler a documentação do Expo v56, mas o código usa `"expo": "~54.0.0"` (`mobile/package.json:14`).
- Horas: a T-0002 reservou 4 h para o monorepo e o F1 do roadmap previa 6 h; o CI ficou com 1 h. Se estourar, o resto vai para a semana 2.

**Próximo status:** "Em execução · semana 1", depois de D1 a D4. Revisão no G0 em 20/12.
