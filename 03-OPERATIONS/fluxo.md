# Fluxo de trabalho

1. **Pedido.** O Founder fala com o Chief of Staff (ou usa `/iniciar-operacao`).
2. **Tarefa.** O Chief of Staff cria a tarefa (`/nova-tarefa`).
3. **Squad mínimo.** 2 ou 3 especialistas, no máximo 4, pela tabela de `01-AGENTS/README.md`.
4. **Plano.** Consolidado em `04-TEMPLATES/plano-de-execucao.md`.
5. **Aprovação do Founder.** Registrada na tarefa.
6. **Implementação** pelo engenheiro da camada, em ramo próprio.
7. **Revisão de código** pelo Tech Lead.
8. **Verificação** pelo QA (e Security & Privacy quando couber), com evidência própria.
9. **Aprovação final do Founder.**
10. **Publicação** pelo DevOps & Release (`/preparar-release`), com confirmação.

Decisões relevantes em qualquer etapa: `/registrar-decisao`.

## Sem o Founder online

Em horários fixos, o Chief of Staff roda um turno pelo roteiro de `turno.md`: lê a fila do HQ, avança até o próximo portão de aprovação e para.
