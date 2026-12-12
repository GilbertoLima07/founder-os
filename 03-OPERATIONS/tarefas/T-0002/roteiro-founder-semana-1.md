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

## S1-06 · Contas das lojas pela opção C (~1 h de você, prazo das lojas à parte)

Escolha sua no chat em 12/12: Google Play como pessoa física agora, Apple como empresa depois do CNPJ. Cada passo abaixo é cadastro seu: os agentes não abrem conta, não pedem número em seu nome e não pagam taxa. Os valores das taxas são **Não verificado**: confira na própria loja antes de pagar.

### Agora (semana 1) · Google Play como pessoa física

1. Use uma conta Google sua, com verificação em duas etapas ligada.
2. Play Console, criar conta do tipo **pessoal**. A Google pede verificação de identidade e de contato (**Não verificado:** a lista exata de documentos hoje).
3. Pague a taxa única de cadastro.
4. Conta pessoal criada depois de 13/11/2023 precisa de teste fechado com 12 testadores por 14 dias antes de publicar (ajuda da Play, 12/12). O plano já conta com isso: teste fechado no ar em 18/02, com as igrejas do piloto.
5. Seu nome aparece como desenvolvedor na Play até os apps passarem para a conta da empresa. **Não verificado:** como é a transferência hoje; o devops confere antes de pedir.

### Em paralelo · abrir a empresa

1. Converse com o contador sobre o tipo. A Apple só aceita como organização uma **pessoa jurídica**; empresário individual entra como pessoa física (ajuda da Apple sobre D-U-N-S, 12/12). **Não verificado:** se o MEI permite atividade de software e como a D&B o classifica. Uma SLU ou LTDA tende a servir.
2. Abertura, custo e prazo são seus e do contador.

### Depois do CNPJ · Apple como empresa (até o fim de fevereiro)

1. **D-U-N-S (gratuito):** consulta de D-U-N-S da Apple com a **razão social** exata. Se não aparecer, peça pela própria consulta (razão social, endereço da sede, endereço de correspondência, contato de trabalho). Até 5 dias úteis para sair e mais 2 para a Apple enxergar.
2. **Separe:** site da empresa com domínio próprio, e-mail nesse domínio, telefone público da empresa e o Apple ID dono, com verificação em duas etapas.
3. **Cadastro:** programa de desenvolvedor da Apple como organização. Você precisa ter poder para assinar pela empresa; a Apple pode ligar para confirmar. Aceitar os termos e pagar a anuidade são seus.
4. **Prazo do plano:** conta aprovada até o fim de fevereiro, para o TestFlight do piloto na semana 12 (01 a 07/03). Se o CNPJ ainda não tiver saído no começo de fevereiro, o plano volta para você decidir.

Evidência: print do cadastro da Play enviado (sem dados de cartão), tipo da empresa escolhido e, depois, prints do D-U-N-S e do cadastro na Apple.

## Sessão com você presente (proposta: antes de 18/12)

O que você aprovou em D3, mas o turno não pode fazer sozinho:

1. Criar o repositório privado `holyflow` no GitHub.
2. Instalar o gitleaks e rodar no histórico completo do `louveflow-pro` (S1-05).
3. Montar o monorepo e rodar `npm install` só das versões travadas (S1-07), com os rascunhos de `rascunhos-monorepo.md`.
4. CI com build, typecheck e gitleaks (S1-08).
5. Se o backup exigir: restaurar, revogar, baixar e pausar (S1-03).
