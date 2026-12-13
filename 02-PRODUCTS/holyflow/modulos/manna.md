# Manna · arquitetura do módulo

| Campo | Valor |
|---|---|
| Tarefa | T-0005 |
| Status | **Proposta** |
| Fase | Pessoal (P1, P2, P5, P6 do roadmap da T-0001) |
| Decisões | D-0003 (área Pessoal do app) · D-0012 (Web única a partir do Manna, Proposta) · D-0015 (conteúdo como dado, Proposta) · D-0013 |
| Cliente | Pessoa (HolyFlow é controladora) |

## 1. O que faz

Uma porção devocional por dia, liberada à 0h no fuso da pessoa, sem adiantar a de amanhã e sem resgatar a de ontem. Recolher (pressionar e segurar) guarda a porção no Vaso. Livre mostra 7 dias do Vaso; pago mostra tudo.

## 2. Componentes

```
App · pessoal/manna         Web · /pessoal/manna (vem do PWA atual)       API · módulo Manna
hoje · vaso · ritmo  ─────►  hoje · vaso · entrar                 ─────►   PorcaoController
lembrete                                                                    VasoController
                                                                            AutorController (só autor)
                                                                                  │
                                    conteudo/manna/*.json ──seed──► Postgres: conteudo_porcoes
```

## 3. Dados

| Tabela | Colunas principais | Regras |
|---|---|---|
| `conteudo_porcoes` | `id`, `ordem`, `ciclo`, `titulo`, `referencia`, `texto`, `frases[]` (ritmo frase a frase), `oracao_ia`, `aplicacoes_ia[]`, `revisada_por`, `publicada_em`, `versao` | Conteúdo global (sem `espaco_id`); vem de `conteudo/manna/` por seed |
| `manna_recolhidas` | `espaco_id` (pessoal), `porcao_id`, `recolhida_em`, `memorial` (bool), `anotacao` | PK `(espaco_id, porcao_id)`. A anotação é dado pessoal sensível (fé): nunca vai à IA, sai na exportação |
| `manna_preferencias` | `espaco_id`, `fuso`, `lembrete_hora`, `lembrete_ativo`, `menos_movimento` | |

A porção do dia é calculada pela API a partir da data de início da pessoa e do fuso: `ordem = dias desde o início + 1`. A API **nunca** entrega a porção de amanhã, nem para o app nem para a web.

## 4. Quem acessa

Só a dona do espaço pessoal. Nenhuma igreja vê nada do Manna de um membro.

## 5. Rotas no app

```
pessoal/manna/
  index.tsx        hoje: porção, recolher, ✦ Transformar em oração
  vaso.tsx         acervo (7 dias no livre, tudo no pago)
  vaso/[id].tsx    porção recolhida, memorial, anotação
  ritmo.tsx        dias seguidos, sem culpa por falha
```

## 6. Endpoints

| Método e rota | Acesso | Notas |
|---|---|---|
| `GET /v1/pessoal/manna/hoje` | dona | Devolve a porção do dia ou "já recolhida" e o horário da próxima |
| `POST /v1/pessoal/manna/hoje/recolher` | dona | Só a porção de hoje; idempotente |
| `GET /v1/pessoal/manna/vaso` | dona | Corta em 7 dias sem direito pago |
| `PUT /v1/pessoal/manna/vaso/{porcaoId}` | dona | Memorial e anotação |
| `GET /v1/pessoal/manna/hoje/oracao` | dona | Lê `oracao_ia` já revisada; não chama IA na hora |
| `POST /v1/autor/manna/porcoes/{id}/ia/oracao` | só o papel interno `autor` | Receita `manna.oracao`; grava como rascunho para revisão |
| `POST /v1/autor/manna/ia/rascunho` | `autor` | Receita `manna.rascunho` (ajuda a escrever além das 60) |

## 7. Integrações

Push (lembrete diário) pela Expo; e-mail pelo Resend só para cadastro e conta.

## 8. Segurança e LGPD

- Exportar e apagar dados dentro do app e da web (P7).
- Usuários do PWA atual entram na conta única sem perder o Vaso (P2), se existirem (**Não verificado**).

## 9. IA

`manna.oracao`: gerada **uma vez por porção** na publicação, revisada pelo autor, servida a todos. Custo por leitor: zero. Detalhes em `../ia-por-app.md`.

## 10. Critérios de aceite

- [ ] Às 23h59 no fuso da pessoa, a API não entrega a porção seguinte (teste com fuso trocado).
- [ ] Livre vê 7 dias do Vaso; pago vê tudo; sem preço no app.
- [ ] A oração exibida tem `revisada_por` preenchido.
- [ ] Mesmo progresso no app e na web.

## 11. Pendências

1. Ritmo de escrita depois das 60 porções (risco anotado na T-0001).
2. Se o PWA tem usuários e de qual Supabase lê.
