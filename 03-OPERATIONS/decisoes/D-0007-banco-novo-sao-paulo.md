# D-0007 · Banco novo no Supabase em São Paulo; projeto pausado só como backup

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Aceita |
| Aprovação do Founder | 2026-12-12, no chat do canal, 11h03 de Brasília: "Aprovo as quatro" (resposta à pergunta do HQ `ev-20261212-0010` sobre D-0007, D-0009, D-0010 e D-0013) |

## Contexto

O projeto "LouveFlow Pro" (us-west-2) está pausado. Sua chave secreta está vazada no git, os arquivos de schema têm políticas RLS abertas ao público em tabelas com dados de visitantes (`schema_v9.sql:47,67,86,103`; `schema_v12.sql:32,35`), faltam as versões v14–v16 no repositório, e o modelo (uma pessoa = uma igreja, `musicos.id` = usuário) não atende D-0002 e D-0004.

## Decisão

Criar um projeto Supabase novo na região `sa-east-1` (São Paulo), com o schema nascendo só das migrações do monorepo. O Founder baixa o backup do projeto pausado; ele é aberto num Postgres local descartável para inventário, e só dados reais e úteis são importados por script. Desenvolvimento no plano gratuito; produção no plano pago a partir do lançamento da fase 1.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Restaurar o projeto pausado e evoluir | Religar reativa a chave vazada; herda políticas abertas e schema desconhecido; modelo incompatível |
| Restaurar e migrar de região depois | Faz o trabalho duas vezes |

## Consequências

- Boas: schema conhecido e versionado; chaves novas; chave JWT assimétrica por padrão; menor latência no Brasil.
- Custos e riscos: usuários antigos (se existirem, **Não verificado**) precisam ser importados ou redefinir senha; plano pago em produção é custo recorrente (valor **Não verificado**, aprovar antes da fase 1); a janela para baixar o backup tem prazo (data da pausa **Não verificado**).
