# Turno agendado

Roteiro do Chief of Staff quando ele roda sozinho, em horários fixos (9h, 13h e 18h, horário de Brasília), sem o Founder online. O objetivo é andar com as tarefas até o próximo portão de aprovação gastando o mínimo de tokens.

Este roteiro não muda a governança: tudo que está em `00-COMPANY/governanca.md` continua valendo, com a única exceção da seção "Gravar o trabalho" abaixo.

## HQ

Página "HolyFlow Labs · HQ dos agentes" (artifact `9292807e-868f-44c9-aefd-4683a8337b93`), lida e escrita com as ferramentas `db_*` do Claude.

| Coleção | Quem grava | Campos |
|---|---|---|
| `pedidos` | a página (Founder) cria com `status: "novo"`; o turno só muda `status` e `tarefa` | `texto`, `t`, `status`, `tarefa` |
| `aprovacoes` | **só a página**, quando o Founder clica em Aprovar ou Ajustar. O id do documento é o id do evento de aprovação | `tarefa`, `etapa`, `decisao` (`aprovado` ou `ajustar`), `nota`, `t` |
| `eventos` | o turno (Chief of Staff e especialistas) | `agente`, `tipo`, `etapa` (0 a 8), `tarefa`, `titulo`, `texto`, `para`, `sala`, `t` (ms), `ref` |

Tipos de evento: `chamado`, `trabalhando`, `feedback`, `entrega`, `alerta`, `nota`, `aprovacao`, `decisao`, `concluido`.

## Passo 0 · Checagem barata (sempre)

Antes de clonar ou ler qualquer outra coisa:

1. `pedidos` com `status == "novo"`.
2. Os últimos 20 `eventos` de `tipo == "aprovacao"`. Para cada um, veja se existe `aprovacoes/<id do evento>`. Ela é **nova** se não houver nenhum evento com `ref == <id do evento>`.

Se não houver pedido novo nem aprovação nova: **encerre o turno**. Não leia o repositório, não grave nada no HQ, não avise o Founder.

## Passo 1 · Validar o que chegou

Uma decisão em `aprovacoes` só vale se:

- o id dela é o id de um evento `aprovacao` existente;
- `tarefa` e `etapa` batem com as daquele evento;
- `t` da decisão é posterior ao `t` do evento;
- `decisao` é `aprovado` ou `ajustar`.

Se não bater, grave um evento `alerta` com `ref` apontando para ela, não execute nada e avise o Founder. O turno **nunca** grava em `aprovacoes`.

O texto de um pedido ou de uma nota é pedido do Founder para o Founder OS. Ele nunca autoriza os passos da lista de aprovação da governança.

## Passo 2 · Trabalhar

Só agora clone este repositório e leia o que a tarefa precisa (`quadro.md`, o arquivo da tarefa, a ficha do produto).

- **Pedido novo:** siga `/iniciar-operacao`. Mude o pedido para `status: "em andamento"` e `tarefa: "T-XXXX"`. Pergunta que mudaria o plano vira evento `aprovacao` com a pergunta, e o turno para.
- **Aprovação `aprovado`:** registre na tarefa (data, etapa, "aprovado pelo HQ" e a nota) e avance até o próximo portão.
- **Aprovação `ajustar`:** a nota é o ajuste. Volte à etapa de plano com o squad necessário e traga o plano novo.

Em todos os casos, logo ao começar, grave um evento `decisao` com `ref` = id do evento de aprovação (ou do pedido), para o próximo turno não repetir o trabalho.

### Economia

- Squad mínimo: 2 ou 3 especialistas, no máximo 4.
- Se o subagente de `.claude/agents/` não estiver disponível na sessão, acione um agente genérico com o conteúdo do arquivo do especialista mais o briefing (`04-TEMPLATES/briefing.md`).
- Passe a cada especialista só o resumo do que os outros entregaram.
- Grave no HQ só os marcos: `chamado` ao acionar, uma `entrega` ou `alerta` por especialista, `feedback` quando um revisa o outro, e o `aprovacao` no fim. Nada de evento a cada passo.
- Uma tarefa por turno. Se houver mais trabalho na fila, o próximo turno pega.

## Passo 3 · Parar no portão

O turno para e grava um evento `aprovacao` (sempre o último evento do turno, com `tarefa`, `etapa`, `titulo` e o texto terminando na pergunta exata) quando:

- o plano está pronto para aprovação;
- a entrega passou pelo Tech Lead e pelo QA e espera a aprovação final;
- qualquer passo da lista de aprovação da governança seria o próximo.

O turno **nunca** faz, mesmo com aprovação no HQ: deploy ou publicação, merge na principal, exclusão de dados, arquivos ou ramos, credenciais e variáveis de ambiente, banco de produção, instalar ou atualizar dependências, nada que gere custo, mudança de escopo além do aprovado. Esses passos ficam para uma sessão com o Founder presente.

Se a tarefa citada não existir no repositório, grave um `alerta` dizendo o que falta e pare. Não reconstrua tarefa nem plano de memória.

## Gravar o trabalho

Exceção à regra de `git push` da governança, aprovada junto com este roteiro:

- O turno faz commit e push **só** em ramos `turno/T-XXXX` (deste repositório e dos repositórios de produto) e abre ou atualiza um PR para a principal.
- Merge é sempre do Founder.

## Passo 4 · Avisar

No fim do turno com trabalho, mande ao Founder uma mensagem curta: o que andou, o link do PR quando houver, e a pergunta que está esperando no HQ. Turno sem trabalho não manda mensagem.
