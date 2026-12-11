# T-0001 · Arquitetura alvo do HolyFlow Labs

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Criada em | 2026-12-11 |
| Pedido do Founder | "Antes da mão na massa vamos arquitetar tudo" |
| Objetivo | Arquitetura alvo e plano por fases aprovados pelo Founder, sem nenhum código |
| Squad | software-architect, tech-lead, security-privacy-engineer; product-designer só para a estrutura de navegação do app |
| Responsável pela execução | software-architect |
| Revisores independentes | tech-lead (viabilidade e quebra), security-privacy-engineer (riscos) |
| Arquivos permitidos | `02-PRODUCTS/holyflow/`, `03-OPERATIONS/` |
| Status | Em planejamento |

## Critérios de aceite

- [ ] Arquitetura alvo cobre: app único com módulos (D-0003), conta única (D-0002), direitos de acesso por igreja e por pessoa (D-0004), compra só no site (D-0005).
- [ ] Modelo de dados do núcleo: contas, igrejas, membros e papéis, assinaturas, direitos de acesso.
- [ ] Estrutura do repositório definida (monorepo ou não), com motivo.
- [ ] Plano de recuperação do código: Manna (da Vercel), Atlas (HTML), Hope v2 (Antigravity ou refazer).
- [ ] Correção dos 7 achados de `arquitetura.md` ordenada por gravidade.
- [ ] Riscos de segurança e LGPD classificados, incluindo dados de crianças do Kids.
- [ ] Roadmap revisado, cabendo em 10 a 12 h por semana, com portões.
- [ ] Decisões novas registradas como Proposta, para o Founder aceitar.

## Fora do escopo

- Escrever ou alterar código dos produtos.
- Religar o banco, trocar chaves ou publicar qualquer coisa.

## Riscos

- O projeto Supabase pausado pode não restaurar.
- O código do Hope v2 pode estar perdido.

## Aprovações

| Data | Etapa | Palavras do Founder |
|---|---|---|
| 2026-12-11 | Time v2 | "aprovado o time" |
| 2026-12-11 | Recriar o Founder OS no GitHub | "crie os agentes de novo e faça o repositório" |

## Registro de execução

| Data | Quem | O que | Evidência |
|---|---|---|---|
| 2026-12-11 | Chief of Staff | Founder OS recriado com o time v2 e a HolyFlow registrada | Commit inicial deste repositório |
