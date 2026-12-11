# Arquitetura alvo · HolyFlow Labs

| Campo | Valor |
|---|---|
| Tarefa | T-0001 |
| Autor | software-architect |
| Data | 2026-12-11 |
| Status | **Proposta** (nada aqui vale até o Founder aceitar as ADRs D-0006 a D-0015) |
| Respeita | D-0002 conta única · D-0003 app único com módulos · D-0004 assinatura de pessoa ou de igreja, Doxa avulso · D-0005 compra só no site |
| Revisores | tech-lead (viabilidade e quebra), security-privacy-engineer (riscos e LGPD) |

Convenção: tudo que cita arquivo e linha foi lido no commit `1084318` de `louveflow-pro` e no commit `0f45204` de `holyflow-landing`. O que não deu para conferir daqui está marcado **Não verificado**. Nenhum build foi executado: não há `dotnet` instalado neste ambiente (**Não verificado** que a API compila).

---

## 1. Estado atual verificado (complemento ao `arquitetura.md`)

### 1.1 Como funciona hoje

- **Login:** o app manda e-mail e senha para a API (`mobile/src/api/auth.ts:25`). A API entra no Supabase Auth e **emite um JWT próprio** HS256 de 24 h com `tenant_id`, `role` e `plano` (`AuthController.cs:245-275`). Há três lugares que emitem token: `AuthController.cs:245`, `ConvitesController.cs:230`, `HopeFlowAuthController.cs:227`. Sem refresh e sem revogação.
- **Quem é membro de qual igreja** está espalhado em quatro lugares: `igrejas.usuario_id` (dono, `schema_v2.sql:2`), `musicos.id` = id do usuário (`schema_v17.sql:28-42`), `membros_pendentes.usuario_id`, `hopeflow_membros.id`. Como `musicos.id` é a chave primária e é o id do usuário, **uma pessoa só pode estar em uma igreja**. Isso bloqueia D-0004 (músico que toca em várias igrejas).
- **Plano** é uma coluna de texto em `igrejas.plano` com padrão `'pro'` (`schema_v9.sql:19`); o login também assume `"pro"` quando falta (`AuthController.cs:98`, `220`). Ou seja, todo mundo é "pro".
- **Banco:** a API acessa via chave secreta (ignora RLS). O app só usa o Supabase para trocar senha (`app/(auth)/reset-senha.tsx:45`, `app/(auth)/login.tsx:44`).
- **Pagamento, e-mail e WhatsApp:** não há nenhuma integração com Asaas, Resend ou Evolution API no código. O site cita o Asaas só nos termos (`holyflow-landing/termos.html:130`). A tela "Cancelar plano" é simulada: um `setTimeout` mostra "Seu plano foi cancelado com sucesso" sem chamar nada (`mobile/app/settings/cancel-subscription.tsx:86-95`).
- **Repositórios:** os dois são privados (conferido via API do GitHub). `louveflow-pro` tem um único commit e carrega um app web legado em Firebase (`index.html`, `index.js`, `database.js`, `doxaflow-v1-estavel.zip`, `temp_restore/`, `unzipped_stable/`).

### 1.2 Achados novos (além dos 7 do `arquitetura.md`)

| # | Achado | Onde | Gravidade |
|---|---|---|---|
| N1 | **Chave secreta do Supabase** (`sb_secret_…`) e a URL do projeto em texto puro, versionadas no git | `louveflow-pro/radar_soul_e2e.js:3-4` | Crítica |
| N2 | Políticas RLS `FOR ALL TO public USING (true)` em `visitantes`, `jornada_eventos`, `identidade_soul`, `registro_uso_ia`, `hopeflow_convites`, `hopeflow_membros`; leitura, inserção e atualização públicas em `membros_pendentes` e `convites`. Com a chave pública do app, qualquer pessoa leria nome, telefone, endereço, data de nascimento e **pedido de oração** de visitantes. Se estão aplicadas no banco: **Não verificado** (banco pausado) | `supabase/schema_v9.sql:47,67,86,103`; `schema_v12.sql:32,35`; `schema_v2.sql:44-75` | Crítica |
| N3 | Cadeia de escalada: como `hopeflow_membros` aceita escrita pública (N2), alguém insere a si mesmo como membro de qualquer igreja e o login devolve um JWT com o `tenant_id` dela | `AuthController.cs:178-217` + `schema_v12.sql:35` | Crítica |
| N4 | `POST /api/ai/setlist` (controller anônimo) lê o JWT **sem validar assinatura** (`ReadJwtToken`) e usa o `tenant_id` dele: um token forjado lê o DNA musical e o repertório de qualquer igreja | `AIController.cs:13`, `168-180` | Crítica (parte do achado 2) |
| N5 | `PUT /api/igrejas/{id}` recebe a entidade inteira e grava `usuario_id`, sem checar papel: qualquer membro pode trocar o dono da igreja | `IgrejaController.cs:94-104`; `SupabaseService.cs:214-227` | Alta |
| N6 | `GET /api/membros/status/{userId}` anônimo aceita e-mail e devolve status e nome da igreja (enumeração de pessoas) | `MembrosController.cs:486-525` | Média |
| N7 | `RateLimitIAService` libera quando falha (fail-open) e conta baixando todas as linhas do mês | `RateLimitIAService.cs:383-399` | Média |
| N8 | `new HttpClient()` a cada chamada (esgota sockets sob carga) | `RateLimitIAService.cs:344`, `SupabaseService.cs:206` e todos os controllers do Hope | Baixa |
| N9 | Cancelamento de plano simulado diz ao usuário que cancelou | `cancel-subscription.tsx:86-95` | Média (confiança e direito do consumidor) |

### 1.3 Ajustes aos 7 achados originais

- **Achado 3 (Setlists):** confirmado sem `[Authorize]` e com `igrejaId` da URL (`SetlistController.cs:8-10`, `19-24`). A saída já usa DTO (`linha 25`); o problema real é a **entidade entrando pelo corpo** (`[FromBody] Setlist`, linhas 31 e 43), o que permite gravar qualquer coluna.
- **Achado 6 (Cultos sem limite de IA):** nesta versão o `CultosController` injeta `AIService` mas não o chama (`CultosController.cs:20,26`). **Não reproduzido.** O problema que sobra é estrutural: o Groq é chamado de três lugares diferentes (`AIService.cs:25`, `SoulController.cs:58`, `RadarController.cs:241`) e só dois passam pelo limite.
- **Achado 1:** a chave do Gemini aparece em `ANTIGRAVITY_PROMPT.md:16` e `:454`. A chave em `unzipped_stable/database.js:5` e `temp_restore/database.js:5` é **outra** (configuração web do Firebase `doxaflow-95cfa`, impressão digital diferente). Chave web do Firebase não é segredo por si, mas o projeto Firebase legado precisa ser desligado ou ter regras conferidas (**Não verificado**).

---

## 2. Visão em componentes

```
                    ┌────────────────────────────── Clientes ──────────────────────────────┐
                    │                                                                       │
  App HolyFlow (Expo)         Web HolyFlow (Next.js, Vercel)             Site (HTML, Vercel)  │
  · Minha igreja (Doxa,       · /pessoal  Manna + Atlas                  · holyflowlabs.com.br│
    Hope+Soul, Kids, Zelo)    · /conta    perfil, igrejas, excluir conta · planos e preços    │
  · Pessoal (Manna, Atlas,    · /assinar  escolha de plano → Asaas       · botão "Assinar" →  │
    Doxa pessoal)             · /igreja/[id]/plano (só admin)              Web /assinar       │
  · sem preço, sem link de                                                                    │
    compra (D-0005)           Página do visitante Hope (/c/{slug}, servida pela API)          │
                    └───────────────┬───────────────────────────┬───────────────────────────┘
                                    │ 1. login (só Auth)        │ 2. dados (Bearer JWT do Supabase
                                    ▼                           ▼    + X-Igreja-Id quando houver)
                         Supabase Auth (SP)          API HolyFlow (.NET 8, Railway)
                         · e-mail+senha, OTP         · valida JWT via JWKS
                         · emite JWT (1 h) +         · ContextoAcesso: conta, igreja ativa,
                           refresh                     papéis, direitos (cache 60 s)
                                                     · módulos: Doxa, Hope, Soul, Manna, Atlas,
                                                       Conta, Cobrança, (Kids, Zelo)
                                                     · Gateway de IA (único caminho ao Groq)
                                                     · Webhook Asaas (público, com token)
                                                     · Worker interno: reprocessa eventos,
                                                       expira direitos, jornada do Hope
                                                                │ REST/RPC com chave secreta
                                                                ▼
                                                  Supabase Postgres (sa-east-1, São Paulo)
                                                  · RLS ligada em tudo, zero política para
                                                    anon/authenticated (banco fechado)
                                                  · migrações versionadas no monorepo
                                                                │
              Serviços externos: Groq (IA) · Asaas (cobrança) · Resend (e-mail) ·
              Evolution API (WhatsApp, fase 3) · EAS (builds e OTA) · Vercel · Railway
```

| Componente | Responsabilidade | Fala com | Onde moram os dados |
|---|---|---|---|
| App HolyFlow | Toda a experiência mobile; decide o que mostrar a partir de `/v1/me` | Supabase Auth (só login), API | Sessão no aparelho (armazenamento seguro); nada de negócio local, exceto cache e Modo Palco offline |
| Web HolyFlow | Pessoal na web, conta, compra e gestão de plano | Supabase Auth, API | Nenhum dado próprio |
| Site | Marketing, preços, termos, privacidade | Nada (links para a Web) | Nenhum |
| API | Única porta para os dados; autoriza cada chamada; integra IA, Asaas, Resend, WhatsApp | Postgres, Groq, Asaas, Resend, Evolution | Postgres |
| Supabase Auth | Fonte única de identidade (D-0002) | — | `auth.users` |
| Postgres | Dados de todos os mundos, isolados por espaço | — | Região São Paulo |

Regra de dependência: **cliente nunca fala com o banco** (só com o Auth). Isso faz da API o único lugar a auditar (D-0013).

---

## 3. Modelo de dados do núcleo

### 3.1 Ideia central: o "espaço" (D-0009)

Toda informação de negócio pertence a um **espaço**. Um espaço é uma **igreja** ou o **espaço pessoal** de uma conta (criado automaticamente no cadastro). Assim:

- assinatura de igreja e assinatura de pessoa (D-0004) são a mesma coisa: assinatura de um espaço;
- o músico avulso tem o repertório próprio no espaço pessoal e vê as escalas das igrejas onde é membro;
- o isolamento é uma regra só: toda linha tem `espaco_id`, e a API só aceita o espaço se a conta tiver vínculo ativo com ele.

### 3.2 Tabelas

Tipos: `uuid` com `gen_random_uuid()`, datas `timestamptz`. Campos de auditoria (`criado_em`, `atualizado_em`) omitidos abaixo, mas presentes em todas.

**Identidade e espaços**

| Tabela | Colunas principais | Chaves e regras |
|---|---|---|
| `contas` | `id` (= `auth.users.id`), `nome`, `email`, `telefone`, `aceite_termos_versao`, `aceite_termos_em`, `excluida_em` | PK `id`. Criada por gatilho no cadastro do Auth, junto com o espaço pessoal |
| `espacos` | `id`, `tipo` (`igreja` \| `pessoal`), `nome`, `dono_conta_id`, `slug` (único, só igreja), `cidade`, `uf`, `logo_url`, `cor_tema`, `status` (`ativo` \| `suspenso` \| `excluido`) | Um espaço `pessoal` por conta: índice único parcial `(dono_conta_id) WHERE tipo='pessoal'` |
| `membros_espaco` | `espaco_id`, `conta_id`, `status` (`pendente` \| `ativo` \| `removido`), `convidado_por`, `aprovado_por`, `aprovado_em` | PK `(espaco_id, conta_id)`. Substitui `musicos.id`, `membros_pendentes`, `hopeflow_membros` e `igrejas.usuario_id` |
| `papeis_membro` | `espaco_id`, `conta_id`, `papel` | PK `(espaco_id, conta_id, papel)`. Papéis: `dono`, `admin`, `lider_louvor`, `musico`, `recepcao`, `cuidado`, `lider_kids`, `professor_kids`, `voluntario`, `membro` |
| `convites` | `id`, `espaco_id`, `codigo_hash`, `papel_inicial`, `expira_em`, `usos_max`, `usos`, `criado_por` | Código guardado como hash; validação só pela API, com limite por IP |
| `perfil_musico` | `conta_id`, `instrumentos[]`, `tonalidade_vocal` | Dado da pessoa, vale em todas as igrejas |

Mapa papel → módulo fica **no código da API** (uma constante versionada, revisada pelo Tech Lead), não em tabela: muda pouco e é mais fácil de auditar. Exemplo: `doxa` ← `dono, admin, lider_louvor, musico`; `hope` ← `dono, admin, recepcao, cuidado`; `kids` ← `dono, admin, lider_kids, professor_kids`.

**Catálogo, planos, assinaturas e direitos (D-0010)**

| Tabela | Colunas principais | Chaves e regras |
|---|---|---|
| `modulos` | `codigo` (`doxa`, `doxa_pessoal`, `hope`, `soul`, `kids`, `zelo`, `manna`, `atlas`), `area` (`igreja` \| `pessoal`), `status` (`ativo` \| `beta` \| `manutencao` \| `oculto`), `disponivel_ios`, `disponivel_android`, `disponivel_web` | `status=manutencao` é a chave de desligar um módulo sem nova versão nas lojas (mitigação de D-0003) |
| `planos` | `id`, `codigo` (`gratis`, `equipe`, `ministerio`, `igreja_grande`, `doxa_musico`, `pessoal_plus`…), `titular_tipo` (`igreja` \| `pessoal`), `preco_centavos`, `ciclo` (`mensal` \| `anual`), `ativo`, `versao` | Preço só existe aqui e só sai por endpoints da Web |
| `plano_modulos` | `plano_id`, `modulo_codigo`, `limites` (jsonb: `ia_mes`, `membros_max`, `visitantes_mes`…) | PK `(plano_id, modulo_codigo)` |
| `assinaturas` | `id`, `espaco_id`, `plano_id`, `status` (`trial` \| `ativa` \| `inadimplente` \| `cancelada` \| `expirada`), `periodo_fim`, `carencia_ate`, `cancelar_no_fim`, `asaas_customer_id`, `asaas_subscription_id` (único), `contratada_por_conta_id` | No máximo uma assinatura não encerrada por espaço (índice único parcial) |
| `direitos` | `id`, `espaco_id`, `modulo_codigo`, `origem` (`assinatura` \| `gratis` \| `trial` \| `cortesia`), `assinatura_id`, `limites` (jsonb), `valido_de`, `valido_ate`, `revogado_em` | **A API só lê esta tabela** para decidir acesso. É recalculada por uma função do banco sempre que uma assinatura muda |
| `eventos_pagamento` | `id`, `provedor` (`asaas`), `evento_id` (único), `tipo`, `payload` (jsonb), `recebido_em`, `processado_em`, `tentativas`, `erro` | Idempotência pelo `evento_id` (o Asaas entrega "pelo menos uma vez") |
| `uso_ia` | `espaco_id`, `conta_id`, `tipo`, `tokens`, `em` | Consumo de cota feito por função atômica (`consumir_cota_ia`), que insere e conta na mesma transação |

**Transversais**

| Tabela | Para quê |
|---|---|
| `consentimentos` | `titular_tipo` (`conta` \| `visitante` \| `crianca`), `titular_id`, `finalidade`, `versao_termo`, `dado_por_conta_id` (responsável, no caso de criança), `dado_em`, `revogado_em` |
| `auditoria` | `espaco_id`, `conta_id`, `acao`, `alvo_tipo`, `alvo_id`, `em`. Toda ação de admin e toda leitura de dado de criança ou de visitante |

**Domínios dos mundos** (migrados do schema atual, trocando `igreja_id` por `espaco_id`): Doxa (`musicas`, `cultos`, `culto_musicas`, `escalas`, `indisponibilidades`, `dna_musical`, `avisos`, `mensagens`), Hope (`visitantes`, `jornada_eventos`, `identidade_soul`), Pessoal (`conteudo_jornadas`, `conteudo_etapas`, `progresso_pessoal`, `devocionais`), Kids e Zelo só na fase 4.

**Kids (reservado, sem código até a fase 4):** criança **não tem conta**. Tabelas `kids_criancas` (dados mínimos; alergias e saúde são dado sensível) e `kids_responsaveis` (`crianca_id`, `conta_id`). Sem consentimento específico e em destaque de um responsável registrado em `consentimentos`, o cadastro não é salvo. Toda leitura vai para `auditoria`. A classificação completa fica com o security-privacy-engineer.

### 3.3 Como o acesso é decidido

```
pode(conta, espaço, módulo) =
      membros_espaco(espaço, conta).status = 'ativo'
  AND existe direito ativo (espaço, módulo) com valido_ate > agora e revogado_em nulo
  AND papel da conta no espaço habilita o módulo   (espaço pessoal: dono habilita tudo)
  AND modulos.status ∈ {ativo, beta}
```

Doxa avulso (D-0004): o músico com direito `doxa_pessoal` no espaço pessoal tem repertório próprio. As escalas das igrejas onde ele é membro aparecem na rota `/v1/me/escalas`, que lê as escalas de todos os espaços onde há vínculo ativo, **mesmo que ele não tenha plano pessoal** (a igreja já pagou o Doxa).

### 3.4 Do banco atual para o novo

| Hoje | Alvo |
|---|---|
| `igrejas` + `igrejas.usuario_id` + `igrejas.plano` | `espacos (tipo=igreja)` + `papeis_membro (dono)` + `assinaturas`/`direitos` |
| `musicos` (id = usuário) | `membros_espaco` + `papeis_membro (musico/lider_louvor)` + `perfil_musico` |
| `membros_pendentes`, `hopeflow_membros` | `membros_espaco (status=pendente/ativo)` + papéis |
| `convites`, `hopeflow_convites` | `convites` único, código com hash |
| `registro_uso_ia` | `uso_ia` |
| `setlists` / `setlist_musicas` e `cultos` | Unificar em `cultos` + `culto_musicas` (há os dois modelos hoje; qual o app usa de verdade: **Não verificado**, decidir com o tech-lead) |

---

## 4. Estrutura do app único

### 4.1 Rotas (expo-router)

```
app/
  _layout.tsx                    provedores: sessão Supabase, cliente HTTP, cache de /v1/me
  (auth)/entrar · cadastro · recuperar-senha · convite/[codigo]
  (app)/_layout.tsx              exige sessão; carrega /v1/me; bloqueia se versão < versaoMinima
    (abas)/_layout.tsx           Início · Minha igreja · Pessoal · Perfil
      index.tsx                  Início: próximas escalas (todas as igrejas) + devocional do dia
      igreja.tsx                 grade de módulos da igreja ativa; seletor de igreja no topo
      pessoal.tsx                grade: Manna, Atlas, Doxa pessoal
      perfil.tsx                 conta, minhas igrejas, sair, excluir conta
    igreja/[igrejaId]/
      doxa/…                     repertório, cultos, escalas, modo-palco, ferramentas
      hope/…                     visitantes, cuidado, radar, soul
      kids/…  zelo/…             fase 4
      admin/…                    membros, papéis, convites, situação do plano (sem preço)
    pessoal/
      manna/…  atlas/…  doxa/…
```

As 33 telas atuais do Doxa entram em `igreja/[igrejaId]/doxa/` quase sem mudança de UI; muda só a fonte da igreja ativa (parâmetro da rota em vez do `authStore`).

### 4.2 Como o app decide o que mostrar

1. Depois do login, o app chama `GET /v1/me`. Resposta (sem preço, nunca):

```json
{
  "conta": { "id": "…", "nome": "…" },
  "versaoMinimaApp": "1.0.0",
  "pessoal": { "espacoId": "…", "modulos": [
      { "codigo": "manna", "estado": "liberado" },
      { "codigo": "atlas", "estado": "liberado", "limites": { "jornadas": 3 } } ] },
  "igrejas": [ { "id": "…", "nome": "…", "logoUrl": "…", "papeis": ["admin", "musico"],
      "modulos": [
        { "codigo": "doxa", "estado": "liberado" },
        { "codigo": "hope", "estado": "bloqueado", "aviso": "Disponível no plano Ministério" },
        { "codigo": "kids", "estado": "manutencao" } ] } ]
}
```

2. Estados: `liberado` (abre), `bloqueado` (cadeado com o texto do D-0005, **só enviado a admin/dono**), `manutencao` (cartão cinza, "voltamos logo"). Módulo que a pessoa não pode ver **não vem na resposta**.
3. O registro de módulos no app (`src/modulos/registro.ts`: código, cor, ícone, rota raiz) só define a aparência. Quem decide se aparece é a resposta da API.
4. Cada `_layout.tsx` de módulo confere o estado e, se não for `liberado`, volta para a grade. A API confere de novo em cada chamada: a tela é conveniência, a API é a regra.
5. O app manda `X-Igreja-Id` com o `igrejaId` da rota em toda chamada de módulo de igreja; a API ignora qualquer `igreja_id` no corpo.
6. `/v1/me` é recarregado ao abrir o app, ao voltar do segundo plano e ao receber uma notificação "seu plano mudou". Correções de JavaScript saem por EAS Update; um módulo quebrado é desligado por `modulos.status`.

### 4.3 Na API

- Atributos por endpoint: `[RequerModulo("doxa")]`, `[RequerPapel("admin","lider_louvor")]`. Um filtro monta o `ContextoAcesso` (conta pelo `sub` do JWT, espaço pelo `X-Igreja-Id` validado em `membros_espaco`, papéis, direitos) com cache em memória de 60 s, invalidado quando chega webhook do espaço.
- Endpoints com preço ficam só em `/v1/web/*` (planos e checkout). O Tech Lead confere a cada revisão que nenhum DTO usado pelo app tem campo de preço ou URL de compra.

---

## 5. Autenticação (D-0008)

**Alvo:** o cliente (app e web) entra direto no Supabase Auth com `supabase-js` (e-mail e senha; código por e-mail depois). A API não recebe senha e não emite token. Ela valida o JWT do Supabase: assinatura pelas chaves públicas do endpoint JWKS do projeto (projeto novo já nasce com chave assimétrica), emissor `https://<ref>.supabase.co/auth/v1`, audiência `authenticated`, validade. O token não carrega igreja nem plano: isso vem do `ContextoAcesso`, sempre atual.

**Migração:**

| Passo | O que muda |
|---|---|
| 1 | Banco novo com gatilho `auth.users → contas + espaço pessoal` |
| 2 | API: trocar `AddJwtBearer` com segredo próprio (`Program.cs:56-80`) pela validação do Supabase; criar `ContextoAcesso` e `GET /v1/me` |
| 3 | Apagar `AuthController`, `HopeFlowAuthController` e a emissão de token do `ConvitesController`. `ingressar` passa a só criar o vínculo; o app recarrega `/v1/me` |
| 4 | App: `authStore` passa a guardar a sessão do Supabase (com renovação automática) em vez de `doxaflow_token`. A sessão pode passar do limite de tamanho do armazenamento seguro; usar o padrão de sessão cifrada indicado pela documentação do Supabase para Expo (**Não verificado** neste SDK, validar num teste de 1 h) |
| 5 | Usuários antigos: se houver usuários reais no backup (**Não verificado**), importar `auth.users` com os hashes de senha para o projeto novo; se forem poucos (menos de ~50), pedir redefinição de senha por e-mail |
| 6 | Excluir conta dentro do app (`DELETE /v1/me`), exigência da Apple |

Login social: Google e Apple entram juntos depois do lançamento (a Apple exige "Entrar com a Apple" quando há outro login social).

---

## 6. Estrutura do repositório (D-0006)

**Recomendação: um monorepo novo, `holyflow`, sem o histórico do `louveflow-pro`.**

```
holyflow/
  apps/
    api/        .NET 8 (vem de backend/DoxaFlow.API, renomeado HolyFlow.Api)
    mobile/     Expo SDK 54, app "HolyFlow" (vem de mobile/)
    web/        Next.js: Pessoal + conta + assinar (vem do código recuperado do Manna)
    site/       HTML estático (vem de holyflow-landing)
  packages/
    contrato/   tipos TypeScript gerados do OpenAPI da API (app e web usam os mesmos)
    marca/      cores dos mundos, fontes, ícones
  supabase/
    migrations/ única fonte da verdade do schema (Supabase CLI)
    seed/       módulos, planos, conteúdo do Atlas e do Manna
  conteudo/     atlas/*.json, manna/*.json (versionados, revisáveis)
  legado/       atlas-original.html (cópia fiel, sem segredos)
  .github/workflows/  api.yml, mobile.yml, web.yml, segredos.yml (filtro por pasta)
```

Por quê:
- **Founder solo com agentes:** um repositório = um contexto. Uma mudança de contrato na API e a tela que a usa entram no mesmo PR e na mesma revisão do Tech Lead.
- **Repositório novo e limpo:** o histórico atual tem a chave secreta do Supabase e a chave do Gemini, mais o app Firebase legado e zips. Copiar só o código vivo evita carregar isso adiante. (Revogar as chaves continua obrigatório; um repo novo não "desvaza" nada.)
- **Sem ferramenta de monorepo:** só workspaces do npm para `mobile`, `web` e `packages`; a API tem a própria solução .NET. Vercel aponta para `apps/web` e `apps/site`; Railway para `apps/api`; EAS para `apps/mobile`.
- `louveflow-pro` e `holyflow-landing` ficam arquivados (só leitura) depois da cópia.

---

## 7. Banco: restaurar ou criar novo (D-0007)

**Recomendação: criar projeto novo em São Paulo (`sa-east-1`). O projeto pausado serve só como fonte de backup.**

| Critério | Restaurar "LouveFlow Pro" (us-west-2) | Novo em São Paulo |
|---|---|---|
| Chave secreta vazada (N1) | Volta a valer ao religar; precisa revogar na hora | Chaves novas |
| Políticas abertas (N2) e schema sem v14–v16 no repo | Herdados; schema real desconhecido | Schema nasce das migrações |
| Modelo de dados | Incompatível com conta única e espaço | Nasce no modelo alvo |
| JWT | Projeto antigo provavelmente com segredo simétrico (**Não verificado**) | Chave assimétrica por padrão |
| Latência para o Brasil | Costa oeste dos EUA | Mesmo país |
| Esforço | Religar + limpar + migrar | Migrações do zero + importar o que valer |

Passos:
1. **Founder** baixa o backup do banco e os arquivos do Storage do projeto pausado **antes que a janela de restauração feche** (a data da pausa é **Não verificado**; a documentação do Supabase hoje fala em restauração pelo painel dentro de um prazo e, depois dele, só download do backup).
2. O backup é aberto num Postgres local descartável para inventário: quantas igrejas, contas e músicas reais existem (**Não verificado**). Só dados reais e úteis são importados por script para o banco novo.
3. Ambiente de desenvolvimento no plano gratuito; produção no plano pago só no lançamento da fase 1 (projetos gratuitos pausam por inatividade). Custo exato: **Não verificado**, levantar antes do portão da fase 1.

---

## 8. Integrações

| Serviço | Para quê | Como falha | O que fazemos | Custo |
|---|---|---|---|---|
| Supabase Auth + Postgres | Login e dados | Fora do ar: nada funciona | Plano pago em produção (sem pausa, com backup diário); Modo Palco funciona offline com o culto baixado | **Não verificado** |
| Groq (Llama 3.3 70B) | Cifras, setlists, Soul, Radar | Lento, 429, fora do ar | Gateway único com tempo limite, cota por espaço **fechando quando falha** (fail-closed), mensagem amigável | Por token; **Não verificado** |
| Asaas | Assinaturas (PIX, boleto, cartão) | Webhook atrasado, duplicado ou fila pausada após falhas | Gravar evento e responder 200 rápido; idempotência por `evento_id`; worker reprocessa; conciliação diária consultando as assinaturas ativas; carência de 7 dias antes de bloquear | Por transação; **Não verificado** |
| Resend | E-mails transacionais e de cobrança | Falha de envio | Fila simples com nova tentativa; nada crítico depende só de e-mail | **Não verificado** |
| Evolution API (WhatsApp, fase 3) | Jornada de 30 dias do visitante | Número banido se usar o modo não oficial (WhatsApp Web) | Decidir na fase 3 entre Evolution em modo API oficial do WhatsApp ou o modo não oficial com risco aceito pelo Founder; sem integração no código hoje | **Não verificado** |
| Vercel | Web e site | — | O projeto `mannaflow-web` cobra assinaturas: o plano Hobby da Vercel não permite uso comercial; conferir o plano atual (**Não verificado**) | — |
| Railway | API | Fora do ar | Health check e alerta por e-mail | **Não verificado** |
| EAS (Expo) | Builds e atualização OTA | — | Canal de produção separado do de teste | **Não verificado** |

Pagamento (D-0011): a Web chama `POST /v1/web/assinaturas` → a API cria cliente e assinatura no Asaas e devolve a URL da fatura hospedada pelo Asaas. **Cartão nunca passa pelos nossos servidores.** O webhook (`POST /v1/webhooks/asaas`, público, valida o cabeçalho `asaas-access-token` em tempo constante) grava em `eventos_pagamento` e chama `aplicar_evento_pagamento`, que atualiza `assinaturas` e recalcula `direitos` numa transação.

---

## 9. Plano de recuperação do código

| App | Fonte | Passos | Pronto quando | Prazo |
|---|---|---|---|---|
| **Doxa (mobile + API)** | `louveflow-pro` (git) | Copiar `backend/DoxaFlow.API` → `apps/api` e `mobile/` → `apps/mobile`. Não copiar: `index.*`, `database.js`, zips, `temp_restore/`, `unzipped_stable/`, `radar_soul_e2e.js`, `ANTIGRAVITY_PROMPT.md`, `doxaflow-landing/` (avaliar se vale migrar para `apps/site`) | API compila, app abre no Expo Go, varredura de segredos limpa | Fase 0 |
| **Manna (web)** | Publicação `dpl_D3f1zyZVB63MCBEtmYrCFdN8Ca3S` do projeto `mannaflow-web` | 1) **Congelar:** ninguém publica no `mannaflow-web` até terminar. 2) Listar a árvore de arquivos da publicação e baixar os 38 arquivos. 3) Conferir que `package.json` e o lockfile estão entre eles (**Não verificado**); se faltar o lockfile, fixar versões a partir do build log. 4) Listar só os **nomes** das variáveis de ambiente do projeto. 5) `next build` local + comparar telas com a produção (prints lado a lado). 6) Commit em `apps/web` | Build local passa e as telas `hoje`, `vaso`, `entrar` batem com a produção | Fase 0, primeira semana |
| **Atlas** | HTML único (local exato: **Não verificado**, pergunta ao Founder) | 1) Commit da cópia fiel em `legado/atlas-original.html`. 2) Script extrai as jornadas para `conteudo/atlas/*.json` (título, etapas, referências). 3) Conferir contagem (70+) e amostra de 5 jornadas lida pelo Founder. 4) Seed para `conteudo_jornadas`/`conteudo_etapas` | Contagem bate e amostra aprovada | Fase 0 (cópia) e fase 2 (extração) |
| **Hope v2 (mobile)** | Fora do GitHub, talvez perdido | Busca com tempo limite de 1 h: pastas do Antigravity no notebook pessoal, Drive, builds no EAS (o pacote JS de um build serve de referência de telas, não de fonte). Se o código estava no notebook corporativo devolvido, considerar perdido. **Não recuperar como app separado** (D-0014): reconstruir como módulo `hope/` na fase 3, sobre a API que já existe | Decisão registrada após a busca | Fase 0 (busca), fase 3 (módulo) |

Pendência ligada ao Manna: de qual projeto Supabase o Manna lê hoje (`lib/supabase.ts`) e se ele tem usuários próprios. Se usar o projeto pausado, o Manna em produção já está quebrado; se usar outro projeto, os usuários dele precisam entrar na conta única (**Não verificado**).

---

## 10. Ordem de correção dos achados

Contexto que muda a estratégia: com o banco pausado, Doxa e Hope **não estão em uso**. Então, fora a contenção imediata (passo 1), a correção acontece no monorepo novo, antes de qualquer coisa ir ao ar, e não como remendo no código antigo.

| Ordem | Achados | Gravidade | O que fazer | Quem |
|---|---|---|---|---|
| 1 | **1, N1** | Crítica | Revogar a chave do Gemini e a chave secreta do Supabase; tratar todas as chaves do projeto antigo como vazadas (se ele for religado para baixar backup, revogar antes de qualquer outra coisa). Repositório novo sem esses arquivos; varredura de segredos no CI | Founder (credenciais) + devops |
| 2 | **N2, N3** | Crítica | Banco novo nasce fechado: RLS em tudo, zero política para `anon`/`authenticated`, privilégios revogados. Nunca aplicar `schema_v2/v9/v12` no banco novo | backend |
| 3 | **2, N4** | Crítica | `[Authorize]` + `[RequerModulo]` em todo o `AIController`; apagar a decodificação manual do JWT; todo acesso ao Groq pelo gateway com cota fail-closed | backend |
| 4 | **3, N5** | Crítica/Alta | Setlists e Igreja: `[Authorize]`, espaço só do `ContextoAcesso`, DTO de entrada com campos permitidos (nunca entidade), papel exigido para editar igreja | backend |
| 5 | **Auth (D-0008)** | Alta | Validação do JWT do Supabase; fim dos três emissores de token | backend + mobile |
| 6 | **7** | Alta | Recuperar Manna, Atlas e decidir Hope (seção 9); banco novo (seção 7) | Founder + web |
| 7 | **4** | Alta | Middleware de erro com ProblemDetails sem stack nem `ex.Message`; log estruturado com id de correlação. Inclui os `catch` que devolvem `ex.Message` (`AuthController.cs:74,241`, `AIController.cs:45`, `SetlistController.cs:27`…) | backend |
| 8 | **5, N8** | Alta | Trocar `From<T>()` por um cliente REST tipado (`IHttpClientFactory`) e RPC para operações transacionais; remover o pacote `Supabase` | backend |
| 9 | **6, N7** | Média | Coberto pelo gateway de IA (passo 3) e pela função atômica de cota | backend |
| 10 | **N6, N9** | Média | Remover o endpoint anônimo de status; tirar a tela de cancelamento simulada (gestão de plano vai para a Web, D-0005) | backend + mobile |

Portão de segurança antes de qualquer publicação: teste automático de isolamento (conta da igreja A tenta ler, escrever e apagar dados da igreja B em todo endpoint e recebe 403/404), lista de endpoints públicos conferida um a um contra a regra 6, varredura de segredos limpa.

---

## 11. Regras invioláveis propostas (substituem as atuais quando as ADRs forem aceitas)

1. O banco é acessado só pela API, por `HttpClient` REST tipado (via `IHttpClientFactory`) ou RPC; nunca por `Client.From<T>()`. App e web só usam o Supabase para autenticação.
2. `Ok()` devolve só DTOs de saída; endpoints recebem só DTOs de entrada, nunca entidades do banco.
3. O espaço ativo vem do `ContextoAcesso`: o `X-Igreja-Id` só é aceito se o `sub` do JWT tiver vínculo ativo com o espaço. Nenhum `igreja_id`/`espaco_id` do corpo ou da URL é usado para autorizar.
4. Toda chamada de IA passa pelo gateway de IA, que consome a cota do espaço antes do Groq e fecha quando a cota não pode ser verificada.
5. Nenhum segredo entra no repositório; o CI roda varredura de segredos e bloqueia o merge.
6. Todo endpoint tem `[Authorize]`, salvo os públicos listados um a um (check-in de visitante, página `/c/{slug}`, webhook Asaas com token, validação de convite com limite por IP).
7. Nenhuma compra, preço ou link de compra no app (D-0005). Acesso a módulo vem sempre de `/v1/me` e é conferido de novo em cada endpoint por `[RequerModulo]`.
8. Toda tabela de negócio tem `espaco_id`, RLS ligada e nenhuma política para `anon`/`authenticated`.
9. Dado de criança e de visitante só é lido por papel autorizado e toda leitura vai para `auditoria`.

---

## 12. Riscos e pendências

### Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| **Revisão da Apple para os módulos pessoais pagos.** A regra de serviços multiplataforma da Apple só permite liberar no iOS o que foi comprado fora se o mesmo item também estiver à venda no app; a exceção de serviços corporativos cobre venda a organizações, e há relatos de rejeição quando o mesmo serviço também é vendido a pessoas físicas (Doxa avulso, Manna/Atlas pagos). D-0005 foi aceita com base na mudança de jun/2026 no Brasil; o efeito exato dela sobre esse ponto é **Não verificado** | App rejeitado no iOS | O app nasce com `modulos.disponivel_ios`: se a Apple recusar, os módulos pessoais pagos somem no iOS e seguem na Web e no Android sem nova arquitetura. Pedir ao product-strategist e ao devops-release uma leitura atualizada das regras antes da fase 1 |
| Projeto Supabase pausado não restaura e o backup não baixa | Perda dos dados antigos | Baixar o backup já; o plano não depende desses dados (pré-lançamento) |
| Código do Hope v2 perdido | Retrabalho de telas | Já previsto: Hope vira módulo na fase 3 |
| Dados de fé são sensíveis: a LGPD trata "convicção religiosa" como dado pessoal sensível, e um app de igreja revela isso de todo usuário; Hope guarda pedidos de oração; Kids terá crianças | Exposição legal alta | Banco fechado, auditoria, consentimento registrado, base legal definida pelo security-privacy-engineer antes da fase 3 |
| Um erro num módulo trava a publicação de todos (D-0003) | Atraso | `modulos.status=manutencao` + EAS Update |
| Founder com 10–12 h/semana | Prazo | Fase 0 só com o núcleo; Kids e Zelo fora até ter igrejas pagantes |

### Pendências (perguntas ao Founder)

1. Data da pausa do projeto Supabase e se há usuários e igrejas reais nele.
2. Onde está o HTML do Atlas.
3. Se o Hope v2 estava no notebook corporativo devolvido.
4. De qual projeto Supabase o Manna em produção lê, e se tem usuários.
5. Plano atual da Vercel do `mannaflow-web` (Hobby não permite uso comercial).
6. Se o app Firebase `doxaflow-95cfa` ainda está no ar e pode ser desligado.
7. Teto mensal de custo de infraestrutura aceito até a fase 1.

### Insumo para o roadmap (tech-lead fecha a quebra)

| Fase | Núcleo técnico desta arquitetura | Portão |
|---|---|---|
| 0 · Fundação | Contenção; recuperar Manna/Atlas; busca do Hope; monorepo + CI com varredura; banco novo fechado; núcleo de dados (seção 3); auth Supabase; `ContextoAcesso`; `/v1/me`; achados 1–4 e N1–N5 | Teste de isolamento verde, nenhum endpoint público fora da lista, varredura limpa |
| 1 · App + Doxa | App com abas e grade de módulos; Doxa migrado; Web `/assinar` + webhook Asaas + direitos | Uma igreja de teste assina no site e o Doxa libera no app sozinho em menos de 1 min |
| 2 · Pessoal | Manna e Atlas na área Pessoal e na Web; conteúdo como dado | Conteúdo pago não está no pacote do app (conferido) |
| 3 · Hope + Soul | Módulo Hope; jornada no WhatsApp; LGPD do visitante | Parecer do security-privacy-engineer |
| 4 · Kids e Zelo | Só descoberta; modelo reservado na seção 3.2 | — |
