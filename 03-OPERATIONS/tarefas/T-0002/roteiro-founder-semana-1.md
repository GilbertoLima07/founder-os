# T-0002 · Semana 1 · Roteiro do Founder

Passos que só o Founder faz (credenciais, banco de produção, publicação, contas). Preparado pelo Chief of Staff no turno de 12/12/2026. Nenhum deles foi executado pelos agentes.

Onde o roteiro cita um menu, os nomes vêm da documentação pública do fornecedor e podem ter mudado: o que não foi conferido na tela está marcado **Não verificado**.

Para cada passo, guarde a evidência pedida no `checklist-g0.md`. Prints não podem mostrar o valor de nenhuma chave.

## Antes de começar (5 min)

1. Abra o `louveflow-pro` e confirme os dois pontos onde as chaves estão versionadas: `radar_soul_e2e.js:4` (Supabase) e `ANTIGRAVITY_PROMPT.md:16` (Gemini). Não copie os valores para lugar nenhum.
2. Anote os 4 primeiros e os 4 últimos caracteres de cada chave. Isso basta para achar a chave certa no painel.

## S1-01 · Revogar a chave do Gemini (até 15/12, ~30 min)

1. Descubra onde a chave foi criada. A chave começa com `AIza`. Ela pode estar no Google AI Studio (página de chaves de API) ou no Google Cloud Console, em **APIs e serviços > Credenciais**, no projeto ligado ao AI Studio. **Não verificado:** em qual dos dois ela está.
2. Antes de apagar, abra o uso e a cobrança da chave no período em que ela esteve no repositório (no Cloud Console: **Faturamento > Relatórios**, filtrando a API Generative Language; no AI Studio: a página de uso). Tire o print.
3. Apague a chave. Se algum serviço em uso depende dela, crie uma nova antes e guarde só no gerenciador de segredos do serviço, nunca no repositório.
4. Print da lista de chaves sem a chave antiga.

Se o uso mostrar chamadas que você não reconhece ou cobrança inesperada, pare e avise: vira um incidente com o `devops-release-engineer`.

## S1-02 · Revogar a chave secreta do Supabase (até 15/12, ~30 min)

O projeto está pausado. **Não verificado:** se o painel deixa mexer nas chaves com o projeto pausado. Se não deixar, este passo vira o primeiro passo ao religar o projeto (veja S1-03).

Descubra o tipo da chave em `radar_soul_e2e.js:4`:

**Se começa com `sb_secret_`** (chave secreta nova), conforme o guia do Supabase "Rotate a leaked API key":

1. **Project Settings > API Keys**.
2. Se algo em uso ainda depende dela, crie uma chave secreta nova antes e troque nesses pontos.
3. Apague a chave vazada. Apagar é definitivo.

**Se começa com `eyJ`** (chave `service_role` antiga, um JWT):

1. **Project Settings > API Keys**: crie uma chave secreta nova e uma chave publicável, se algo ainda for usar este projeto.
2. Desative as chaves antigas (`anon` e `service_role` caem juntas). Não reative depois: reativar traz a chave vazada de volta.
3. Revogue também o segredo JWT antigo (**JWT Keys**, guia "JWT Signing Keys" do Supabase). Sem isso, a chave vazada ainda pode ser aceita.

Print da tela de chaves depois da troca, sem mostrar valores.

## S1-03 · Baixar o backup (D4, ~1h30)

Pela documentação do Supabase (12/12/2026): um projeto gratuito pausado pode ser **restaurado** por 90 dias após a pausa. A opção de **baixar** o backup (arquivo `.backup` do banco e os arquivos de cada bucket do Storage) aparece na **Visão geral do projeto** quando o projeto já não pode ser restaurado. **Não verificado:** a data da pausa e, portanto, qual das duas situações vale hoje.

1. Abra o projeto pausado no painel e veja o que ele oferece.
2. **Se aparece a opção de download:** baixe o backup do banco e os arquivos de cada bucket. Guarde fora do repositório. Anote o tamanho e o sha256 de cada arquivo (`sha256sum arquivo` no terminal, ou `Get-FileHash arquivo` no PowerShell).
3. **Se só aparece "Restaurar":** pare. Restaurar religa um banco de produção com as chaves vazadas ativas. Fazemos juntos, numa sessão com você presente, nesta ordem: restaurar, revogar as chaves (S1-02), baixar o backup, pausar de novo.
4. **Se não há nem uma coisa nem outra:** print da tela e registro de "impossível" na T-0002.

## S1-04 · Congelar o `mannaflow-web` (~30 min)

Objetivo: nenhum push novo publica o site sozinho até a semana 2.

1. Vercel, projeto `mannaflow-web`, **Settings > Git**.
2. Desligue a publicação automática. Os caminhos possíveis são desconectar o repositório ou configurar o "Ignored Build Step" para não publicar. **Não verificado:** qual opção o projeto mostra hoje.
3. Não apague o projeto nem a publicação atual: o S1-09 baixa os 38 arquivos dela.
4. Print da configuração.

## S1-06 · Contas da Apple e da Google como empresa (D2, ~1 h de você, prazo das lojas à parte)

Decidido em 12/12 no HQ. Cada passo abaixo é cadastro seu: os agentes não abrem conta, não pedem número em seu nome e não pagam taxa. As taxas das duas lojas geram custo (valor **Não verificado**: confira na própria loja antes de pagar).

### Passo 0 · Confirmar o CNPJ (antes de tudo)

1. Veja se já existe um CNPJ para usar e de que tipo ele é.
2. A Apple só aceita como organização uma **pessoa jurídica**. Empresa individual ("sole proprietorship or single-person business") ela manda cadastrar como pessoa física (ajuda da Apple sobre D-U-N-S, 12/12). Uma LTDA ou SLU tende a servir; **Não verificado:** como a D&B classifica um MEI.
3. Se não houver CNPJ de pessoa jurídica, pare aqui e avise: abrir empresa é cadastro do governo, com custo e prazo próprios, e muda o calendário.

### Passo 1 · D-U-N-S (gratuito)

1. Use a consulta de D-U-N-S da Apple (página "D-U-N-S Number" na ajuda da conta de desenvolvedor) com a **razão social** exata do CNPJ. Nome fantasia não vale.
2. Se a empresa não aparecer, peça o número gratuito pela própria consulta: razão social, endereço da sede, endereço de correspondência e seu contato de trabalho. A D&B pode ligar pedindo documentos da empresa; deixe o cartão CNPJ e o contrato social à mão.
3. Prazo pela Apple: até 5 dias úteis para o número sair e mais 2 para a Apple enxergar. Se passar de duas semanas, a própria página indica o contato da D&B.
4. O mesmo número serve para a Google.

### Passo 2 · O que separar antes de cadastrar

- Site da empresa com domínio próprio e e-mail nesse domínio (as duas lojas pedem; **Não verificado:** se o domínio do HolyFlow já tem e-mail).
- Telefone público da empresa (o mesmo do site ou do cadastro da D&B).
- Conta Google e Apple ID que vão ser donos das contas, com verificação em duas etapas ligada.

### Passo 3 · Google Play (depois do D-U-N-S)

1. Play Console, criar conta do tipo **organização**.
2. Informe D-U-N-S, telefone e site da organização, e o contato e os dados de desenvolvedor. Os e-mails e telefones são verificados por código; nome e endereço da empresa são verificados pelo perfil de pagamentos.
3. Pague a taxa única de cadastro (valor **Não verificado**).
4. Pela ajuda da Play (12/12), o teste fechado de 14 dias com 12 testadores é exigido de contas pessoais criadas depois de 13/11/2023. Com conta de organização ele não deveria ser obrigatório; o piloto de 18/02 segue igual.

### Passo 4 · Apple (depois do D-U-N-S estar visível)

1. Programa de desenvolvedor da Apple, cadastro como **empresa/organização**, com o Apple ID dono.
2. Você precisa ter poder legal para assinar pela empresa; a Apple pode ligar para confirmar.
3. Aceitar os termos e pagar a anuidade são seus (valor **Não verificado**).

Evidência para o G0: tipo do CNPJ, print da consulta ou do pedido do D-U-N-S, e prints dos cadastros enviados nas duas lojas, sem dados de cartão.

## Sessão com você presente (proposta: antes de 18/12)

O que você aprovou em D3, mas o turno não pode fazer sozinho:

1. Criar o repositório privado `holyflow` no GitHub.
2. Instalar o gitleaks e rodar no histórico completo do `louveflow-pro` (S1-05).
3. Montar o monorepo e rodar `npm install` só das versões travadas (S1-07), com os rascunhos de `rascunhos-monorepo.md`.
4. CI com build, typecheck e gitleaks (S1-08).
5. Se o backup exigir: restaurar, revogar, baixar e pausar (S1-03).
