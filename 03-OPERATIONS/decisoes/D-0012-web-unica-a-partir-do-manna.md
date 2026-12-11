# D-0012 · Uma Web HolyFlow (Next.js) a partir do Manna: Pessoal, conta e compra; site continua estático

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Proposta |
| Aprovação do Founder | (pendente) |

## Contexto

D-0003 mantém Manna e Atlas também na web. D-0005 exige um lugar para comprar e gerir planos. O Manna já é um Next.js no ar (`mannaflow-web`); o site é HTML estático e funciona.

## Decisão

O código recuperado do Manna vira `apps/web`, que passa a ter `/pessoal` (Manna + Atlas), `/conta`, `/assinar` e `/igreja/[id]/plano` (só admin). Continua no domínio `manna.holyflowlabs.com.br` até a fase 2, quando ganha um domínio geral com redirecionamento. O site (`apps/site`) segue estático, com preços e o botão "Assinar" levando à Web.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Web separada para checkout | Mais um projeto, mais um login para manter |
| Reescrever o site em Next.js junto | Trabalho sem ganho agora; o site estático atende |

## Consequências

- Boas: um só lugar web com a conta única; reaproveita o que está no ar.
- Custos e riscos: depende de recuperar o código da Vercel; cobrança comercial exige plano pago da Vercel (plano atual **Não verificado**).
