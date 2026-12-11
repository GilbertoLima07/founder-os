# D-0014 · Hope v2: busca com tempo limite e, se não achar, reconstruir como módulo do app

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Proposta |
| Aprovação do Founder | (pendente) |

## Contexto

O app HopeFlow v2 está fora do GitHub, talvez perdido. A API do Hope e do Soul existe em `louveflow-pro/backend/DoxaFlow.API/Controllers/HopeFlow/`. Por D-0003, o Hope deixa de ser app e vira módulo do HolyFlow; o roadmap coloca Hope na fase 3.

## Decisão

Fazer uma busca de no máximo 1 h (pastas do Antigravity, Drive, builds no EAS como referência de telas). Achando ou não, o Hope **não** volta como app separado: é reconstruído como módulo `igreja/[id]/hope/` na fase 3, sobre a API existente (corrigida) e com os componentes do app HolyFlow.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Recuperar o v2 a qualquer custo e portar | Tempo incerto para um código que seria reescrito para virar módulo |
| Pedir ao Antigravity para regenerar o v2 | D-0001 fez do Claude Code a ferramenta principal; gera código fora do padrão novo |

## Consequências

- Boas: tempo do Founder protegido; o módulo nasce no padrão do app único.
- Custos e riscos: telas do Hope feitas de novo (fase 3); decisões de UX do v2 podem se perder se não houver prints.
