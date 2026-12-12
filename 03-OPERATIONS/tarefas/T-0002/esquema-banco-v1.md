# T-0002 · Esquema do banco novo para a v1 (piloto de março)

**Proposta do Chief of Staff no turno de 12/12/2026, para revisão do `software-architect` e do `security-privacy-engineer`. Nada foi criado nem aplicado.**

Base: seção 3 de `02-PRODUCTS/holyflow/arquitetura-alvo.md` (modelo completo) recortada pelo que a T-0002 deixou na v1, mais as exigências do Security para o piloto. Este documento diz **o que entra primeiro e com que regras**; as colunas de cada tabela continuam as da arquitetura.

## Depende de aprovação

O esquema se apoia em D-0007 (banco novo em São Paulo), D-0009 (espaço), D-0010 (direitos materializados) e D-0013 (banco fechado ao cliente), **aceitas pelo Founder em 12/12/2026** ("Aprovo as quatro"), e em D-0008 (login no Supabase, JWT validado na API), que segue como **Proposta** e precisa de resposta antes do JWT na API (semana 4, a partir de 04/01).

## 1. O que entra na v1 e o que fica para depois

| Bloco | Entra na v1 | Fica para depois (motivo) |
|---|---|---|
| Identidade e espaços | `contas`, `espacos`, `membros_espaco`, `papeis_membro`, `convites`, `perfil_musico` | — |
| Catálogo e acesso | `modulos`, `planos`, `plano_modulos`, `direitos`, **`concessoes`** (nova) | `assinaturas`, `eventos_pagamento` (cobrança automática pelo Asaas foi para a v1.1) |
| Transversais | `consentimentos`, `auditoria` | — |
| Doxa | `musicas`, `cultos`, `culto_musicas`, `escalas` | `indisponibilidades` (fora da lista do escopo da v1; **Não verificado** se o piloto precisa), `dna_musical`, `avisos`, `mensagens` (fora do escopo) |
| Push | `dispositivos_push` (nova: `conta_id`, `token`, `plataforma`, `criado_em`, `revogado_em`) para a escala com push da semana 11 | — |
| Outros mundos | — | Hope, Soul, Radar, uso de IA, Pessoal, Kids, Zelo |

`modulos` já nasce com todos os códigos, mas só `doxa` e `doxa_pessoal` com `status = ativo`; os demais `oculto`.

## 2. `concessoes`: o registro do acesso dado à mão

Exigência 8 do Security na T-0002. Na v1, o Founder concede o acesso de cada igreja do piloto depois do pagamento por link do Asaas ou PIX.

| Coluna | Tipo | Regra |
|---|---|---|
| `id` | uuid | PK |
| `espaco_id` | uuid | FK `espacos` |
| `plano_id` | uuid | FK `planos` |
| `valido_de`, `valido_ate` | timestamptz | `valido_ate > valido_de` |
| `concedida_por` | uuid | FK `contas`; só a conta do Founder (lista fixa no código da API) |
| `referencia_pagamento` | text | id do link ou do PIX; nunca dado de cartão |
| `motivo` | text | — |
| `criada_em` | timestamptz | `default now()` |

- **Só acréscimo:** sem `UPDATE` nem `DELETE` (gatilho que recusa os dois). Corrigir = nova linha.
- `direitos` com `origem = 'cortesia'` passa a ter `origem = 'concessao'` e `concessao_id`; uma função do banco recalcula `direitos` a cada nova concessão.
- **Vencimento automático:** `pode(...)` já exige `valido_ate > agora` (seção 3.3 da arquitetura); nenhum job precisa apagar nada.
- A rota da API que concede exige o 2FA do Founder (**Não verificado:** como o Supabase Auth expõe o segundo fator para a API; o architect fecha na semana 4).
- Toda concessão grava em `auditoria`. Logs de acesso guardados por 6 meses.

## 3. Regras de segurança do banco

1. RLS ligada em **todas** as tabelas do schema `public`.
2. Nenhuma política para `anon` nem para `authenticated` (D-0013): o cliente só usa o Supabase para login; tudo o mais passa pela API.
3. Nenhuma política com `USING (true)`.
4. A API usa a chave secreta nova (nunca a chave do projeto pausado) guardada só nas variáveis do Railway.
5. Toda tabela de negócio tem `espaco_id NOT NULL`, com índice.
6. `convites.codigo_hash`: só o hash do código; nunca o código.
7. `contas.excluida_em`: exclusão de conta (N10) anonimiza nome, e-mail e telefone e encerra vínculos; o detalhe fica com o security.

## 4. Ordem das migrações (`supabase/migrations`)

| # | Migração | Semana |
|---|---|---|
| 0001 | Extensões, tipos enumerados, função de `atualizado_em` | 2 |
| 0002 | Identidade e espaços + gatilho que cria conta e espaço pessoal no cadastro do Auth | 2 |
| 0003 | Catálogo (`modulos`, `planos`, `plano_modulos`), `direitos`, `concessoes` e o recálculo | 2 |
| 0004 | `consentimentos`, `auditoria`, RLS ligada em tudo até aqui | 2 |
| 0005 | Doxa (`musicas`, `cultos`, `culto_musicas`, `escalas`) com `espaco_id` e RLS | 3 |
| 0006 | `dispositivos_push` | 3 |
| 0007 | Seed: módulos, planos do piloto, 2 igrejas e 3 contas de teste (dados fictícios) | 3 |

A decisão pendente da arquitetura (seção 3.4) sobre `setlists` × `cultos` fica resolvida para a v1: só `cultos` + `culto_musicas`. O inventário do backup (semana 3) diz se algum dado real precisa ser importado.

## 5. Critérios de aceite do esquema

| Critério | Prova |
|---|---|
| RLS em todas as tabelas | `select relname from pg_class c join pg_namespace n on n.oid = c.relnamespace where n.nspname = 'public' and c.relkind = 'r' and not c.relrowsecurity;` devolve zero linhas |
| Nenhuma política aberta | `select * from pg_policies where schemaname = 'public';` devolve zero linhas, ou só políticas revisadas pelo security e nenhuma com `qual = 'true'` |
| Cliente sem acesso | Chamada REST com a chave publicável em cada tabela devolve vazio ou erro de permissão (log) |
| Concessões só de acréscimo | `UPDATE` e `DELETE` em `concessoes` falham (log) |
| Espaço pessoal automático | Cadastro de conta de teste cria `contas` + `espacos (pessoal)` + `membros_espaco` + papel `dono` (log da consulta) |
| Vencimento | Concessão com `valido_ate` no passado não aparece como direito ativo (log) |
| Migrações reproduzíveis | Banco vazio → aplicar 0001 a 0007 → sem erro, duas vezes seguidas em banco limpo (log) |
