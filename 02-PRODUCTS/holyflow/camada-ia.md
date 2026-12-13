# Camada de IA compartilhada · HolyFlow Labs

| Campo | Valor |
|---|---|
| Tarefa | T-0005 |
| Autor | software-architect, com revisão do security-privacy-engineer |
| Data | 2026-12-13 |
| Status | **Proposta** (vale quando o Founder aceitar a D-0016) |
| Respeita | D-0007 banco em SP · D-0009 espaço · D-0010 direitos · D-0013 banco fechado · regra inviolável 4 (seção 11 da `arquitetura-alvo.md`) |
| Plano de março | Sem mudança. A T-0002 tirou a IA do build da v1; esta camada entra na v1.1 (abril e maio), no lugar do bloco F7 da T-0001 |

Funções de IA de cada app: `ia-por-app.md`.

## 1. Ideia em uma frase

Toda função de IA de todos os apps é uma **receita** guardada no repositório, executada por um único **Gateway de IA** dentro da API. O app nunca fala com o provedor de IA, nunca manda texto livre para o modelo e nunca recebe resultado que não passou por validação.

```
App / Web                API HolyFlow (.NET 8)                                      Groq
───────────              ─────────────────────────────────────────────────────     ─────
botão "✦ Gerar"  ──►  POST /v1/{modulo}/ia/{funcao}                                 Llama 3.3 70B
 (X-Igreja-Id)          [Authorize] [RequerModulo] [RequerPapel]
                        │
                        ▼
                     GatewayIa.Executar(receita, entrada, ContextoAcesso)
                        1 Receita: carrega {id, versão, modelo, limites, esquema}
                        2 Chave: ia_funcoes.status = ativa? (desliga sem versão nova)
                        3 Montagem: só os campos da lista da receita (minimização)
                        4 Cache: mesma entrada + mesma versão → devolve o resultado salvo
                        5 Cota: consumir_cota_ia(espaço, função) — fecha se falhar
                        6 Chamada: IHttpClientFactory, tempo limite 20 s, 1 nova tentativa  ──►
                        7 Validação: JSON no esquema da receita + regras de negócio      ◄──
                           (ex.: toda música sugerida existe no repertório do espaço)
                        8 Registro: ia_execucoes (sem conteúdo pessoal)
                        │
                        ▼
                     rascunho_ia → a pessoa revisa, edita e aprova na tela
```

## 2. Componentes

| Componente | O que faz | Onde vive |
|---|---|---|
| **Receitas** | Um arquivo por função: instrução do sistema, modelo, `max_tokens`, temperatura, esquema JSON da saída, lista de campos de entrada permitidos, exemplos. Versionadas e revisadas por diff | `apps/api/Ia/Receitas/*.yaml` no monorepo |
| **GatewayIa** | Único código que chama um provedor de IA. Os módulos só chamam `GatewayIa.Executar` | `apps/api/Ia/GatewayIa.cs` |
| **Provedor** | Interface `IProvedorIa` com uma implementação Groq. Trocar de provedor (ou usar um modelo menor numa receita) é configuração da receita | `apps/api/Ia/Provedores/` |
| **Montador** | Monta a entrada a partir dos dados do banco com uma lista do que pode ir. Nome, telefone, e-mail, endereço, pedido de oração e qualquer dado de criança **nunca** estão em lista nenhuma | dentro do gateway |
| **Validador** | Confere o JSON pelo esquema e chama a regra de negócio da receita (ids existem, número de itens, tamanho de texto). Falhou: uma nova tentativa; falhou de novo: mensagem amigável e nada é gravado | dentro do gateway |
| **Cota** | Função atômica `consumir_cota_ia(espaco_id, funcao)` que insere e conta na mesma transação. Se o banco não responder, **nega** (fail-closed, achados 6 e N7) | Postgres (RPC) |
| **Cache** | Resultado guardado pelo hash de `(receita, versão, entrada)`. Evita pagar duas vezes pela mesma pergunta e permite gerar uma vez para todos (oração do Manna) | tabela `ia_cache` |
| **Rascunho** | Todo resultado volta como rascunho, com selo "sugerido pela IA". Nada é enviado, publicado ou escalado sem uma pessoa aprovar | tabela do próprio módulo, coluna `origem = 'ia'` |
| **Chave de desligar** | `ia_funcoes.status` (`ativa` \| `pausada`). Pausar uma função esconde o botão no app pela `/v1/me` e a API recusa com 503 amigável | tabela `ia_funcoes` |

## 3. Dados

| Tabela | Colunas principais | Regras |
|---|---|---|
| `ia_funcoes` | `codigo` (`doxa.setlist`, `hope.jornada`…), `modulo_codigo`, `status`, `receita_versao`, `custo_estimado_tokens` | Lida pela `/v1/me` para mostrar ou esconder o botão |
| `uso_ia` (já prevista) | `espaco_id`, `conta_id`, `funcao`, `tokens_entrada`, `tokens_saida`, `em` | Base da cota; acrescenta `funcao` e separa entrada e saída |
| `ia_execucoes` | `id`, `espaco_id`, `funcao`, `receita_versao`, `hash_entrada`, `status` (`ok`, `invalida`, `cota`, `erro_provedor`, `tempo_limite`), `latencia_ms`, `tokens`, `em` | **Sem texto de entrada nem de saída.** Serve para custo, falhas e auditoria. Retenção de 6 meses (Marco Civil) |
| `ia_cache` | `hash`, `funcao`, `receita_versao`, `resultado` (jsonb), `expira_em` | Só para receitas sem dado do espaço (Manna, Kids) ou com repertório como única entrada. Nunca guarda dado pessoal |

Todas com `espaco_id` onde couber, RLS ligada e nenhuma política para `anon`/`authenticated` (D-0013).

Cotas por plano em `plano_modulos.limites` (jsonb, já previsto), por função:

```json
{ "ia": { "doxa.setlist": 30, "hope.jornada": 10, "soul.identidade": 5 } }
```

Os números são proposta do product-manager para discutir com o growth-sales-strategist; o plano Grátis começa com 3 por mês nas funções da igreja.

## 4. Contrato com o app

- Endpoint por função, dentro do módulo: `POST /v1/doxa/ia/setlist`, `POST /v1/hope/ia/jornada`… Cada um herda `[RequerModulo]` e `[RequerPapel]` do módulo.
- Entrada: DTO pequeno e tipado (nunca texto livre sem limite; campos de texto com no máximo 200 caracteres).
- Saída: `{ rascunhoId, itens…, avisos[], cotaRestante }`.
- `/v1/me` ganha, por módulo, `ia: [{ "funcao": "doxa.setlist", "estado": "liberado" | "sem_cota" | "pausado", "restante": 12 }]`. O app desenha o botão a partir disso; sem a entrada, não há botão.
- Erros com ProblemDetails, sem detalhe interno: `ia_sem_cota` (429), `ia_pausada` (503), `ia_resultado_invalido` (422), `ia_indisponivel` (503).

## 5. Na tela (padrão para todos os mundos)

- Um único jeito de pedir: botão com o ícone de faísca (✦) e um verbo ("Sugerir setlist", "Gerar jornada"), na cor do mundo.
- Enquanto pensa: cartão com o que a IA está lendo ("Lendo o tema e o repertório da Colina…"), sem barra de progresso falsa.
- Resultado: cartão "Sugestão" com as ações **Usar**, **Outra sugestão** e **Editar**. "Outra sugestão" consome cota e o app diz quantas restam.
- Sem cota: o botão continua visível, explica o limite do mês e, para admin, mostra o aviso de plano (sem preço, D-0005).
- Selo "sugerido pela IA" fica no item até alguém editar ou aprovar.

## 6. Cuidados que valem para todas as funções

| Tema | Regra |
|---|---|
| **Dados pessoais** | Nome, telefone, e-mail, endereço, data de nascimento, pedido de oração e qualquer dado de criança nunca vão ao modelo. O Montador usa lista de permissão, não de bloqueio. Teste automático confere cada receita contra uma ficha de dados falsos |
| **Fé como dado sensível** | Convicção religiosa é dado sensível na LGPD. O que vai ao modelo é sobre a igreja (repertório, tom, eventos), não sobre pessoas. Transferência internacional ao Groq entra na política e no contrato de operação (security) |
| **Retenção no provedor** | Se o Groq guarda ou treina com as entradas: **Não verificado**. Antes da v1.1, o security lê os termos atuais e registra; se guardar, reavaliar o provedor |
| **Bíblia** | O modelo trabalha só com **referências** ("Isaías 41:10"), nunca recebe nem devolve o texto do versículo. O texto mostrado no app vem da fonte bíblica licenciada que ainda vai ser escolhida (pendência da T-0003). Isso evita versículo inventado ou fora da tradução contratada |
| **Teologia** | Funções que geram texto de ensino (Manna, Atlas, Kids) passam por revisão humana antes de virar conteúdo: no Manna e no Atlas pelo autor, no Kids pelo líder da sala. O app nunca apresenta texto da IA como fato histórico sem fonte |
| **Direitos autorais** | Letra de música não vai ao modelo; o Doxa manda título, tom, BPM e etiquetas |
| **Custo** | Cada receita declara o consumo médio de tokens. Preço por token do Groq: **Não verificado** (a página oficial não mostrou números em 13/12/2026); o devops confere antes da v1.1. Alerta por e-mail quando o gasto do mês passar de um teto que o Founder definir |
| **Menores** | Nenhuma função recebe dado de quem tem menos de 18 anos. As funções do Kids geram material de aula a partir de faixa etária e tema, nunca a partir de crianças |
| **Saída insegura** | O texto gerado é tratado como dado: escapado na tela, sem HTML, sem link. Nenhuma ação automática depende do texto (enviar, escalar, publicar) sem aprovação |

## 7. Ordem de construção (fora das 143 h de março)

| Bloco | O que | Horas (estimativa grosseira, o tech-lead refaz) | Quando |
|---|---|---|---|
| IA0 | Gateway, provedor Groq, cota atômica, `ia_funcoes`, `ia_execucoes`, testes do Montador | 8 (é o F7 da T-0001) | v1.1, abril |
| IA1 | Receita `doxa.setlist` e botão no Doxa | 6 | v1.1, abril |
| IA2 | `/v1/me` com o bloco `ia` e o componente de sugestão compartilhado no app | 3 | v1.1, abril |
| Demais | Uma receita por mundo, quando o mundo for construído (ver `ia-por-app.md`) | 4 a 8 cada | Na fase de cada mundo |

## 8. Critérios de aceite da camada

- [ ] Dado um app sem token, quando chama qualquer `/ia/`, então recebe 401; com token de outra igreja, 403.
- [ ] Dado o banco fora do ar, quando alguém pede uma sugestão, então a API nega (fail-closed) e nenhuma chamada chega ao Groq.
- [ ] Dada uma ficha de dados falsos com nome, telefone e pedido de oração, quando cada receita monta a entrada, então nenhum desses campos aparece (teste automático com log).
- [ ] Dado um resultado com uma música que não está no repertório, então o gateway descarta e não grava o rascunho.
- [ ] Dada `ia_funcoes.status = pausada`, então o botão some no app depois de recarregar `/v1/me` e a API responde 503.
- [ ] `ia_execucoes` não tem nenhuma coluna com texto de entrada ou de saída (conferido no esquema).
