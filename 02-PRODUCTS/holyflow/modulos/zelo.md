# Zelo · arquitetura do módulo

| Campo | Valor |
|---|---|
| Tarefa | T-0005 |
| Status | **Proposta, reservada.** Sem código até a descoberta com igrejas pagantes |
| Fase | Zelo (depois do Hope) |
| Decisões | D-0009 · D-0010 · D-0013 |
| Cliente | Igreja |

## 1. O que faz

Voluntários e seus ministérios (recepção, café, mídia, estacionamento…), indisponibilidades, escala por ministério com confirmação e pedido de troca, e a visão do pastor sobre quem está servindo demais.

## 2. Componentes

```
App · igreja/[id]/zelo                               API · módulo Zelo
painel · ministérios · escalas · trocas  ─────────►  MinisteriosController
                                                     EscalasZeloController ──► Motor de escala
App do voluntário (Início):                          TrocasController          (compartilhado com o Doxa)
"você serve domingo no café" · confirmar · trocar ◄── push
```

O motor de escala é o mesmo do Doxa, extraído para `apps/api/Compartilhado/Escala/` quando o Zelo começar. O piloto do Doxa mostra se ele serve para outros ministérios (T-0003).

## 3. Dados

| Tabela | Colunas principais | Regras |
|---|---|---|
| `zelo_ministerios` | `id`, `espaco_id`, `nome`, `cor`, `lider_conta_id`, `vagas_padrao` (jsonb: função → quantidade) | |
| `zelo_voluntarios` | `espaco_id`, `conta_id`, `ministerio_id`, `funcoes[]`, `maximo_no_mes` | Voluntário é um membro com conta |
| `zelo_eventos` | `id`, `espaco_id`, `data`, `nome`, `culto_id` (opcional, liga ao Doxa) | Um culto do Doxa pode virar evento do Zelo |
| `zelo_escalas` | `id`, `espaco_id`, `evento_id`, `ministerio_id`, `conta_id`, `funcao`, `status` (`pendente`, `confirmado`, `recusado`, `troca_pedida`), `origem` (`manual`, `motor`) | |
| `zelo_pedidos` | `id`, `espaco_id`, `conta_id`, `mes`, `texto` (até 300 caracteres), `regras` (jsonb, preenchido pela IA), `revisado_por` | Texto livre do voluntário; a IA só estrutura |
| `zelo_trocas` | `id`, `escala_id`, `pedida_por`, `aceita_por`, `status` | |
| `indisponibilidades` | já existe no Doxa; ganha `espaco_id` e serve aos dois | |

## 4. Quem acessa

| Papel | Faz |
|---|---|
| `voluntario` | Vê e confirma as próprias escalas, pede troca, escreve o pedido do mês |
| Líder do ministério | Monta a escala do ministério, ✦ Gerar escala do mês |
| `admin`, `dono` | Visão geral, alerta de quem serviu acima de N vezes |

## 5. Rotas no app

```
igreja/[igrejaId]/zelo/
  index.tsx                   painel do pastor: quem serviu quanto, alertas
  ministerios/index.tsx
  ministerios/[id].tsx        voluntários e funções
  escalas/[mes].tsx           grade do mês, ✦ Gerar escala do mês
  trocas.tsx
```

## 6. Endpoints

| Método e rota | Acesso | Notas |
|---|---|---|
| CRUD `/v1/zelo/ministerios` | `admin` | |
| `GET /v1/zelo/escalas?mes=` | voluntário (as próprias) · líder (do ministério) | |
| `POST /v1/zelo/escalas/{id}/confirmar` · `/trocar` | voluntário | |
| `PUT /v1/zelo/pedidos/{mes}` | voluntário | |
| `POST /v1/zelo/ia/escala` | líder | Receita `zelo.pedidos` + motor; devolve proposta como rascunho |
| `POST /v1/zelo/escalas/{mes}/publicar` | líder | Manda os pedidos de confirmação |

## 7. Segurança e LGPD

Base legal: contrato ou legítimo interesse; retenção enquanto durar o vínculo (seguranca-lgpd.md). Nada de finanças, dízimo ou patrimônio nesta versão.

## 8. IA

`zelo.pedidos`: a IA lê o pedido em texto livre e devolve regras estruturadas; o motor determinístico monta a escala. Voluntários vão ao modelo como ids, nunca por nome. Detalhes em `../ia-por-app.md`.

## 9. Critérios de aceite

- [ ] 80% das escalas respondidas no app (métrica do escopo).
- [ ] A escala gerada respeita todas as indisponibilidades e o máximo por mês (teste com 30 voluntários e 5 domingos).
- [ ] Ninguém publica escala sem revisão do líder.

## 10. Pendências

1. Descoberta com as igrejas do piloto: como escalam voluntários hoje e quanto pagariam (T-0003).
