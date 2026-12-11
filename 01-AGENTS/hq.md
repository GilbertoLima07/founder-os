# HQ dos agentes

Escritório virtual (estilo Gather Town) onde o Founder vê o time trabalhando: https://claude.ai/artifact/K6mH7iqnLmsMcEXBoCX6Av (artifact `9292807e-868f-44c9-aefd-4683a8337b93`).

O HQ lê, em tempo real, um banco de eventos. **O Chief of Staff registra um evento a cada passo da operação**, e o agente correspondente anda pelo mapa e fala o texto. As aprovações que o Founder dá no HQ voltam pelo mesmo banco.

## Quando registrar

Em sessões que têm as ferramentas de artifacts do claude.ai (`db_write`, `db_list`). Sem elas (Claude Code local, por exemplo), siga o trabalho normalmente e diga ao Founder que o HQ não foi atualizado. **Não verificado:** se o Claude Code local tem essas ferramentas.

## Eventos · `eventos/<id>`

Um documento por evento, id `ev-AAAAMMDD-NNNN`, sempre com `t` (milissegundos, hora real do evento).

| Campo | Valores |
|---|---|
| `agente` | id do agente (`chief-of-staff`, `product-manager`, `tech-lead`…) ou `founder` |
| `tipo` | `pedido` · `nota` · `chamado` · `trabalhando` · `entrega` · `alerta` · `feedback` · `devolvido` · `aprovacao` · `decisao` · `concluido` |
| `etapa` | 0 Pedido · 1 Descobrir · 2 Desenhar · 3 Aprova o plano · 4 Construir · 5 Revisar · 6 Verificar · 7 Aprova a entrega · 8 Publicar |
| `texto` | uma ou duas frases curtas, o que de fato aconteceu |
| `para` | id do agente que recebe (em `feedback` e `devolvido`) |
| `tarefa`, `titulo` | `T-XXXX` e o título, no primeiro evento da tarefa |
| `sala` | opcional, para o agente ir a outra sala que não a da etapa (`estrategia`, `estudio`, `revisao`, `founder`, `oficina`, `lab`, `lancamento`) |

Regras:

- Só registre o que aconteceu de verdade. Nada de evento para "parecer ocupado".
- `chamado` quando um agente é acionado; `entrega` ou `alerta` quando ele devolve; `feedback` quando a entrega de um muda o trabalho de outro.
- `aprovacao` sempre que o fluxo para esperando o Founder.
- `concluido` no fim da tarefa: o time volta às mesas.

## Aprovações · `aprovacoes/<id do evento de aprovacao>`

`{tarefa, etapa, decisao: "aprovado" | "ajustar", nota, t}`. Antes de seguir um fluxo parado, leia com `db_get`. Registre na tarefa a decisão com a data e a nota do Founder, como faria com uma aprovação no chat.

## Pedidos · `pedidos/<id>`

`{texto, t, status: "novo"}`, criados pelo botão "Iniciar trabalho". Quando o Founder disser "comece o pedido do HQ", leia os pedidos com status `novo`, abra a tarefa e troque o status para `em andamento`.
