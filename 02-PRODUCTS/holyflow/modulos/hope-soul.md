# Hope + Soul · arquitetura do módulo

| Campo | Valor |
|---|---|
| Tarefa | T-0005 |
| Status | **Proposta** |
| Fase | Hope (depois do Pessoal; roadmap da T-0001: blocos H1 a H9) |
| Decisões | D-0014 (reconstruir como módulo, não recuperar o app v2) · D-0009 · D-0010 · D-0013 |
| Cliente | Igreja (controladora dos dados); HolyFlow é operadora |

## 1. O que faz

O visitante faz check-in por QR no navegador, sem instalar nada. A recepção vê a lista, o cuidado acompanha, e uma jornada de 30 dias no WhatsApp mantém o contato até ele voltar ou pedir para sair. O Soul define o jeito da igreja falar, usado nas mensagens.

## 2. Componentes

```
Visitante (navegador)          App HolyFlow · igreja/[id]/hope           API · módulo Hope
/c/{slug}  ──────────────►     visitantes · cuidado · jornada · soul ──► VisitantesController
página servida pela API        painel · (radar: depois)                  JornadaController
form curto + consentimento                                               SoulController
                                                                         CheckinPublicoController (anônimo)
                                                                                 │
                                    Worker interno ◄─────────────────────────────┤
                                    · a cada 5 min: passos de jornada vencidos   │
                                    · 1x por dia: retenção de 30 dias            │
                                                 │                               │
                                                 ▼                               ▼
                                    WhatsApp (API oficial ou Evolution, H1)   Postgres (SP)
```

## 3. Dados

| Tabela | Colunas principais | Regras |
|---|---|---|
| `visitantes` | `id`, `espaco_id`, `primeiro_nome`, `nome_completo`, `whatsapp_e164`, `como_conheceu`, `perfil_acolhimento` (`primeira`, `familia`, `jovem`, `retorno`), `status` (`novo`, `contatado`, `voltou`, `saiu`, `anonimizado`), `responsavel_conta_id`, `checkin_em`, `apagar_em` | `apagar_em = checkin_em + 30 dias` por padrão; o worker anonimiza no prazo |
| `visitante_oracao` | `visitante_id`, `espaco_id`, `texto`, `consentimento_id` | Tabela separada, consentimento separado; só os papéis `cuidado`, `dono`, `admin` leem; toda leitura vai para `auditoria`; **nunca entra em receita de IA** |
| `jornadas` | `id`, `espaco_id`, `nome`, `perfil_acolhimento`, `status` (`rascunho`, `ativa`, `pausada`), `origem` (`manual`, `ia`), `aprovada_por`, `aprovada_em` | Na v1 do Hope, uma jornada ativa por igreja; várias jornadas depois |
| `jornada_passos` | `id`, `jornada_id`, `dia`, `horario`, `objetivo`, `texto`, `ordem` | Texto com marcadores da lista fechada |
| `jornada_envios` | `id`, `espaco_id`, `visitante_id`, `passo_id`, `agendado_para`, `status` (`agendado`, `enviado`, `falhou`, `cancelado`), `provedor_msg_id`, `enviado_em` | Único por (visitante, passo): o worker não envia duas vezes |
| `contatos_cuidado` | `id`, `espaco_id`, `visitante_id`, `conta_id`, `canal`, `nota_curta`, `em` | Nota curta sem campo livre longo |
| `soul_identidade` | `espaco_id` (PK), `respostas` (jsonb), `tom_de_voz`, `boas_vindas`, `frase_sintese`, `palavras_usar[]`, `palavras_evitar[]`, `status` (`rascunho`, `aprovada`), `aprovada_por` | Um por igreja |
| `checkin_links` | `espaco_id`, `slug`, `ativo`, `rotacionado_em` | O slug do QR pode ser trocado se vazar |

Consentimento do check-in em `consentimentos` (`titular_tipo = visitante`, finalidade `jornada_whatsapp`; outra finalidade para `oracao`).

## 4. Quem acessa

| Papel | Vê | Faz |
|---|---|---|
| `recepcao` | Lista de visitantes (nome e status) | Check-in assistido, marcar "voltou" |
| `cuidado` | Visitantes atribuídos, contatos, pedido de oração com consentimento | Registrar contato, gerar texto de jornada |
| `admin`, `dono` | Tudo do módulo, painel | Ativar jornada, aprovar Soul, rotacionar QR, apagar visitante |
| Visitante (sem conta) | Só a própria página de check-in | Enviar o formulário uma vez; responder SAIR |

## 5. Rotas no app

```
igreja/[igrejaId]/hope/
  index.tsx              painel: visitantes da semana, % que voltou em 30 dias
  visitantes/index.tsx   lista com filtro por status
  visitantes/[id].tsx    ficha, contatos, atribuir a voluntário
  checkin.tsx            QR para imprimir + check-in assistido
  jornada/index.tsx      passos, estado, ✦ Gerar jornada
  jornada/[passoId].tsx  editar passo
  soul/index.tsx         questionário, ✦ Gerar identidade, aprovar
```

## 6. Endpoints

| Método e rota | Acesso | Notas |
|---|---|---|
| `GET /c/{slug}` | Público | Página HTML leve servida pela API; anti-robô (desafio invisível) e limite por IP |
| `POST /v1/publico/checkin/{slug}` | Público | Valida consentimento obrigatório; nunca revela outros dados da igreja (achado N4) |
| `GET /v1/hope/visitantes` · `GET /v1/hope/visitantes/{id}` | `recepcao`+ | DTO sem oração para `recepcao` |
| `POST /v1/hope/visitantes/{id}/contatos` | `cuidado`+ | |
| `GET/PUT /v1/hope/jornada` · `POST /v1/hope/jornada/ativar` | `cuidado`+ / ativar só `admin` | |
| `POST /v1/hope/ia/jornada` | `cuidado`+ | Receita `hope.jornada` |
| `GET/PUT /v1/hope/soul` · `POST /v1/hope/soul/aprovar` | `admin` | |
| `POST /v1/hope/ia/soul` | `admin` | Receita `soul.identidade` |
| `POST /v1/webhooks/whatsapp` | Público com assinatura | Entrega, leitura e respostas; "SAIR" cancela os envios pendentes na hora |

## 7. Integrações

| Serviço | Uso | Decisão pendente |
|---|---|---|
| WhatsApp | Jornada | H1: API oficial da Meta (modelos aprovados, custo por conversa) ou Evolution (sem custo por mensagem, risco de banimento). Interface `IEnvioWhatsApp` permite as duas |
| Groq (pelo gateway) | Jornada e Soul | Sem dado de visitante |

## 8. Segurança e LGPD

- Base legal: consentimento destacado no check-in, registrado com versão do texto. Pedido de oração com consentimento separado e opcional.
- Retenção: 30 dias de jornada, depois anonimizar (`primeiro_nome` vira "Visitante", telefone apagado), salvo se a pessoa virou membro com conta.
- Toda leitura de ficha de visitante vai para `auditoria`.
- O texto do consentimento cabe sem rolar num celular de 360 px (ponto da T-0003).
- Achados N4 e N5 (T-0001) são critérios de aceite do módulo.

## 9. IA

- `hope.jornada` e `soul.identidade` (detalhes em `../ia-por-app.md`). As duas geram rascunho; jornada só vai para `ativa` com aprovação de admin.
- Radar (de onde vêm os visitantes, quem esfria): **depois**, e só com dados agregados, sem nomes.

## 10. Critérios de aceite do módulo

- [ ] Check-in em menos de 60 s num celular, sem conta.
- [ ] Sem consentimento marcado, o check-in não grava nada.
- [ ] "SAIR" cancela todos os envios pendentes em até 1 minuto.
- [ ] Teste A×B: recepção da igreja A não vê visitante da igreja B.
- [ ] Nenhuma receita de IA recebe `visitante_oracao` ou dado de contato (teste automático).
- [ ] O worker anonimiza no dia 30 (log de execução).

## 11. Pendências

1. H1: API oficial do WhatsApp ou Evolution (decisão do Founder com o security).
2. Parecer do advogado sobre a base legal do visitante e a retenção.
