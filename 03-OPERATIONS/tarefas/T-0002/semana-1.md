# T-0002 · Semana 1 (14 a 20/12/2026)

Quebra do Tech Lead (proposta), feita no turno de 11/12/2026 depois da aprovação da T-0002 no HQ.

**Portão G0 (20/12):** as duas chaves revogadas (com prints), backup baixado (com tamanho e hash) ou registrado como impossível, relatório do gitleaks e o `mannaflow-web` congelado.

| Id | O que é | Responsável | h | Depende de | Precisa do Founder? | Critério de aceite (evidência) |
|---|---|---|---|---|---|---|
| S1-01 | Revogar a chave do Gemini e ver o uso e a cobrança dela no período | Founder | 0,5 | — | Credenciais | Print da chave revogada e da tela de uso |
| S1-02 | Revogar a chave secreta do Supabase (`radar_soul_e2e.js:4`) | Founder | 0,5 | — | Credenciais | Print. **Não verificado:** se o painel deixa revogar com o projeto pausado |
| S1-03 | Baixar o backup do banco e do Storage do projeto pausado | Founder | 1,5 | S1-02 | Banco de produção (se precisar restaurar) | Arquivo com tamanho e sha256, ou registro de "impossível" |
| S1-04 | Congelar o `mannaflow-web`: desligar a publicação automática | Founder | 0,5 | — | Publicar | Print da configuração |
| S1-05 | Rodar o gitleaks em todo o histórico, num clone separado | devops + security | 1 | D3 | Dependências (instalar o gitleaks) | Relatório. Tudo o que aparecer volta para S1-01/02 |
| S1-06 | Abrir a conta da Google Play como pessoa física; Apple como empresa depois do CNPJ (opção C) | Founder | 1 | D2 | Custos (valor **Não verificado**) | Prints dos cadastros enviados |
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

## Resposta do Founder (12/12/2026)

"aprovado" no HQ, sem nota (`aprovacoes/ev-20261211-0020`). Validada pelo turno: mesmo id do evento de aprovação, mesma tarefa e etapa, horário posterior.

| Decisão | Como ficou | Quem faz e quando |
|---|---|---|
| D1 | (a) revogar as duas chaves | Founder, até 15/12, pelo `roteiro-founder-semana-1.md` |
| D2 | (b) **Empresa**, respondida no HQ às 09h55 (`aprovacoes/ev-20261212-0003`, nota "Empresa") | Founder: CNPJ, D-U-N-S e cadastros, pelo roteiro. Falta saber se já existe CNPJ e de que tipo |
| D3 | (a) D-0006 aceita, repositório privado `holyflow`, push em ramos, `npm install` só das versões travadas, gitleaks | Criar o repositório, instalar o gitleaks e rodar `npm install` ficam para uma sessão com o Founder presente: o turno não cria repositório nem instala nada (`turno.md`). S1-05, S1-07 e S1-08 esperam essa sessão |
| D4 | (a) baixar o backup pelo painel | Founder, pelo roteiro. Se o painel exigir restaurar o projeto, é banco de produção: sessão com o Founder presente |

## Preparado pelo turno de 12/12

- `roteiro-founder-semana-1.md`: passo a passo de S1-01, S1-02, S1-03, S1-04 e S1-06.
- `checklist-g0.md`: as evidências que fecham a semana em 20/12.
- `rascunhos-monorepo.md`: árvore, `package.json` dos workspaces, CI e `AGENTS.md`, em texto, para a sessão do monorepo.
- `esquema-banco-v1.md`: recorte do banco novo para a v1, tabela `concessoes`, ordem das migrações e critérios de aceite.
- `semana-2.md`: semana 2 (21 a 27/12) detalhada, com critérios de aceite.

## Pendências

- HTML do Atlas: o Founder enviou em 12/12 (`atlasflow-landing.html` e `atlasflow-app.html`). Estão na pasta do projeto no Claude Duet, fora dos repositórios; S1-10 os copia para `legado/` quando o monorepo existir. sha256 de referência (12/12): `atlasflow-app.html` ee70221f…02ab5 (257.274 bytes) e `atlasflow-landing.html` dfe6a38d…cdda2 (40.691 bytes).
- **Não verificado:** a data da pausa do Supabase, o plano da Vercel do `mannaflow-web` (o Hobby não permite uso comercial), se existe CNPJ e o acesso do devops ao GitHub para o clone completo.
- O gitleaks precisa de um clone completo do `louveflow-pro` (a cópia usada nesta quebra é rasa).
- O `mobile/AGENTS.md` manda ler a documentação do Expo v56, mas o código usa `"expo": "~54.0.0"` (`mobile/package.json:14`).
- Horas: a T-0002 reservou 4 h para o monorepo e o F1 do roadmap previa 6 h; o CI ficou com 1 h. Se estourar, o resto vai para a semana 2.

## Sem CNPJ ainda (12/12): impacto e opções

O Founder informou no chat em 12/12: ainda não há CNPJ, ele vai abrir. As contas de empresa dependem de três passos em fila: abrir a empresa (prazo e custo **Não verificado**; costuma pedir contador e registro na junta, e o fim de ano pode atrasar), D-U-N-S (até 5 dias úteis + 2 para a Apple) e a verificação de cada loja (prazo **Não verificado**). A data do plano é contas aprovadas até 07/02, e o teste fechado da Play entra em 18/02.

| Opção | O que é | Efeito no plano de março |
|---|---|---|
| A | Esperar o CNPJ e abrir as duas lojas como empresa | Cabe se a empresa sair até meados de janeiro. Se atrasar, o teste fechado de 18/02 escorrega e o piloto de 08/03 fica em risco |
| B | Abrir as duas lojas como pessoa física agora e passar os apps para a empresa depois | Calendário original, que já contava com os 14 dias de teste fechado. O seu nome aparece como vendedor até a transferência (transferência entre contas: **Não verificado** nas duas lojas) |
| C | Google como pessoa física agora; Apple como empresa quando o CNPJ sair | A Play segue o calendário. A Apple só é necessária para o TestFlight do piloto (semana 12, 01 a 07/03): dá cerca de 10 semanas para CNPJ, D-U-N-S e cadastro |

**Escolha do Founder (chat, 12/12, 10h28): C.** "3, pode ser!", respondendo à lista A, B, C.

Recomendação do Chief of Staff era **C**. Tira a Play do caminho crítico e deixa a empresa com folga onde o nome dela mais aparece. O tipo da empresa conta: a Apple só aceita pessoa jurídica como organização, e **Não verificado** se o MEI permite a atividade de software e se a D&B o trata como pessoa jurídica.

## O que muda com contas de empresa

- **Prazo:** o D-U-N-S leva até 5 dias úteis para sair e mais 2 para a Apple enxergar (página de ajuda da Apple, 12/12). Depois vêm as verificações das duas lojas (prazo **Não verificado**). Ainda cabe nos 07/02 se o pedido do D-U-N-S sair na semana 1.
- **Tipo de empresa:** a Apple só aceita como organização uma pessoa jurídica; empresário individual se cadastra como pessoa física. **Não verificado:** como a D&B classifica um MEI. Se não houver CNPJ de pessoa jurídica, abrir um é cadastro do governo, com custo e prazo próprios, e o plano volta para decisão.
- **Play:** o teste fechado de 14 dias com 12 testadores é exigido de contas pessoais. Com conta de empresa ele deixa de ser obrigatório para publicar; o piloto de 18/02 continua, porque é como as igrejas recebem o app.
- **O que a Google pede da empresa:** D-U-N-S, telefone e site da organização, e e-mails e telefones verificados por código (Play Console Help, 12/12).

**Status:** "Em execução · semana 1" desde 12/12. Revisão no G0 em 20/12.
