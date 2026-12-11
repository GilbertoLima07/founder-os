# D-0011 · Assinatura criada pela API no Asaas, pagamento na fatura hospedada do Asaas, webhook idempotente

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Proposta |
| Aprovação do Founder | (pendente) |

## Contexto

D-0005 põe toda compra no site. Não existe hoje nenhuma integração com o Asaas no código. O Asaas entrega webhooks "pelo menos uma vez", sem assinatura criptográfica, autenticados por um token no cabeçalho `asaas-access-token`, e pode pausar a fila após falhas seguidas.

## Decisão

- A Web (`/assinar`, com login da conta única) chama `POST /v1/web/assinaturas`; a API cria cliente e assinatura no Asaas e devolve a URL da fatura hospedada (PIX, boleto, cartão). Cartão nunca passa pelos nossos servidores.
- `POST /v1/webhooks/asaas` é público, compara o token em tempo constante, grava em `eventos_pagamento` (único por `evento_id`) e responde 200 rápido; a função `aplicar_evento_pagamento` atualiza `assinaturas` e recalcula `direitos` numa transação.
- Um worker dentro da API reprocessa eventos pendentes, expira direitos após a carência (7 dias) e faz conciliação diária com o Asaas.
- Cancelamento e troca de plano acontecem na Web.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Formulário de cartão próprio com tokenização | Mais tela, mais risco e escopo de segurança de cartão |
| Links de pagamento manuais do Asaas | Não amarram a assinatura à conta/igreja; liberação manual |
| Processar o evento antes de responder | Asaas penaliza endpoint lento e pausa a fila |

## Consequências

- Boas: liberação automática em segundos; nada de dado de cartão; duplicatas inofensivas.
- Custos e riscos: tarifas do Asaas por transação (**Não verificado**); precisa de conta Asaas de produção e token configurado (credenciais: aprovação do Founder).
