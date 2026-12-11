---
name: iniciar-operacao
description: Inicia uma operação do Founder OS a partir de um pedido do Founder - entende o pedido, identifica o produto, cria a tarefa, monta o squad mínimo e traz o plano para aprovação.
---

# /iniciar-operacao

Use quando o Founder trouxer um pedido novo. O texto depois do comando é o pedido.

1. **Entenda o pedido.** Identifique o produto em `02-PRODUCTS/README.md`. Se o pedido for ambíguo a ponto de mudar o plano, faça no máximo 3 perguntas objetivas antes de seguir.
2. **Crie a tarefa** com `/nova-tarefa`.
3. **Monte o squad mínimo** pela tabela "Quem acionar" de `01-AGENTS/README.md`: 2 ou 3 especialistas, no máximo 4.
4. **Acione** cada especialista com um briefing (`04-TEMPLATES/briefing.md`), em sequência quando um depende do outro.
5. **Consolide** em `04-TEMPLATES/plano-de-execucao.md`, salvo na pasta da tarefa.
6. **Peça aprovação** ao Founder, terminando com a pergunta exata do que será executado.

Nada é implementado antes da aprovação registrada.
