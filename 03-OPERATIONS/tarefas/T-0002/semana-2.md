# T-0002 · Semana 2 (21 a 27/12/2026)

**Proposta do Chief of Staff no turno de 12/12/2026, para revisão do `tech-lead`.** As decisões do banco (D-0007, D-0009, D-0010 e D-0013) foram aceitas pelo Founder em 12/12 ("Aprovo as quatro"), então o banco começa em 21/12 se o G0 fechar. Semana de Natal: 6 h no calendário da T-0002 (build Android 2 h, banco novo 4 h).

**Entra na semana só se:** o G0 de 20/12 fechou (`checklist-g0.md`) e o monorepo `holyflow` existe com o CI verde. O que sobrar da semana 1 (S1-08, S1-09 ou S1-10) entra primeiro e empurra o S2-04.

| Id | O que é | Responsável | h | Depende de | Precisa do Founder? | Critério de aceite (evidência) |
|---|---|---|---|---|---|---|
| S2-01 | Build Android de desenvolvimento no EAS, a partir de `apps/mobile`, com o Expo 54 atual | mobile + devops | 2 | S1-07, S1-08 | Credenciais (login na conta Expo); custo do EAS **Não verificado** | Log do build com sucesso; app instalado num Android real; print da tela de login. Nenhuma tela cortada da v1 (IA, compositor) acessível |
| S2-02 | Criar o projeto Supabase de desenvolvimento em São Paulo (D-0007) | Founder, com devops | 0,5 | D-0007 aceita (12/12) | Credenciais; plano gratuito (custo zero **Não verificado**) | Print do painel com a região de São Paulo; chaves só no gerenciador de segredos, nada no repositório (gitleaks zerado) |
| S2-03 | Escrever as migrações 0001 a 0004 de `esquema-banco-v1.md` no ramo | backend | 2,5 | S2-02 (D-0009, D-0010, D-0013 aceitas em 12/12) | Dependências, se precisar instalar a CLI do Supabase | Arquivos em `supabase/migrations`; aplicação em banco limpo sem erro, duas vezes (log) |
| S2-04 | Provar o banco fechado | backend → security | 1 | S2-03 | — | As consultas de `pg_class` e `pg_policies` da seção 5 do esquema (log); chamada com a chave publicável sem dados (log); `UPDATE` em `concessoes` falha (log) |

**Total: 6 h.** Revisão: tech-lead revisa S2-01 e S2-03; QA confere as evidências; security assina o S2-04.

## O que fica pronto para a semana 3

- Migrações 0005 a 0007 (Doxa, push, seed) e o inventário do backup num Postgres local descartável, se o S1-03 trouxe o arquivo.
- Se o build do S2-01 falhar por causa do workspace (resolução de módulos do Metro, risco da D-0006), o conserto entra antes do banco na semana 3.

## Riscos da semana

- **Natal:** se a semana render menos de 6 h, sai o S2-04 primeiro; ele vira a primeira tarefa da semana 3.
- **Aprovações:** D-0007, D-0009, D-0010 e D-0013 aceitas em 12/12. Ainda precisam de aprovação no próprio passo: criar o projeto Supabase (S2-02, credenciais, feito pelo Founder) e instalar a CLI do Supabase, se for preciso (S2-03). A D-0008 (login no Supabase, JWT validado na API) segue como Proposta; ela não trava a semana 2, mas precisa de resposta antes do JWT na API (semana 4, a partir de 04/01).
- **EAS:** login, plano e limite de builds gratuitos **Não verificado**. Se houver custo, para e volta para aprovação.
