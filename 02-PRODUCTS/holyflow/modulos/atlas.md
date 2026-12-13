# Atlas · arquitetura do módulo

| Campo | Valor |
|---|---|
| Tarefa | T-0005 |
| Status | **Proposta** |
| Fase | Pessoal (P3, P4, P5 do roadmap da T-0001) |
| Decisões | D-0003 · D-0015 (conteúdo como dado, Proposta) · D-0013 |
| Cliente | Pessoa; a landing também fala com igrejas (decisão de público pendente, T-0003) |
| Material lido | `atlasflow-app.html` (28 jornadas, 127 etapas, 7 crônicas, 94 versículos), enviado pelo Founder em 12/12 |

## 1. O que faz

Jornadas de estudo bíblico em etapas curtas: cada etapa tem a referência, um texto de leitura e um fato histórico ou de língua original, e cada jornada fecha com uma oração e um gesto. Tipos: Fio, Retrato, Pergunta e Kids. Também há crônicas, a galáxia de versículos, quiz e narração pela voz do aparelho.

## 2. Componentes

```
legado/atlas-original.html ──script de extração──► conteudo/atlas/*.json ──seed──► Postgres
                                                                                         │
App · pessoal/atlas · catálogo · jornada · crônica · galáxia ─────► API · módulo Atlas ──┘
Web · /pessoal/atlas  (mesmas telas)                                CatalogoController
                                                                    JornadaController (progresso)
                                                                    TrilhaController (trilhas por IA)
```

O conteúdo pago **não vai no pacote do app**: cada etapa é pedida à API, que confere o direito (D-0015).

## 3. Dados

| Tabela | Colunas principais | Regras |
|---|---|---|
| `conteudo_jornadas` | `id`, `slug`, `titulo`, `tipo` (`fio`, `retrato`, `pergunta`, `kids`), `cor`, `descricao`, `faixa_idade`, `livre` (bool), `oracao`, `gesto`, `versao`, `revisada_em` | Global, vem do seed |
| `conteudo_etapas` | `id`, `jornada_id`, `ordem`, `referencia`, `texto`, `fato`, `fato_fonte` | `fato_fonte` nasce vazio: a revisão teológica (T-0003) preenche |
| `conteudo_cronicas` | `id`, `titulo`, `texto`, `livre` | |
| `atlas_progresso` | `espaco_id` (pessoal), `jornada_id`, `etapa_atual`, `concluida_em` | |
| `atlas_trilhas` | `id`, `espaco_id`, `titulo`, `descricao`, `origem` (`ia`), `criada_em` | Trilha montada pela IA, só com etapas existentes |
| `atlas_trilha_etapas` | `trilha_id`, `etapa_id`, `dia`, `por_que` | FK para `conteudo_etapas`: impossível apontar para etapa que não existe |
| `atlas_quiz_respostas` | `espaco_id`, `jornada_id`, `acertos`, `em` | |

## 4. Quem acessa

Só a dona do espaço pessoal. As Trilhas Kids são lidas por um adulto com a criança: **criança não tem conta**. Se um dia as trilhas infantis tiverem perfil de criança, entram as regras de dado de menor (pendente, T-0003).

## 5. Rotas no app

```
pessoal/atlas/
  index.tsx            catálogo e constelação, ✦ Montar minha trilha
  jornada/[slug].tsx   etapas, narração, epílogo com oração e gesto
  trilha/[id].tsx      trilha sob medida
  cronica/[id].tsx
  galaxia.tsx
  quiz/[slug].tsx
  preferencias.tsx     menos movimento, narração
```

## 6. Endpoints

| Método e rota | Acesso | Notas |
|---|---|---|
| `GET /v1/pessoal/atlas/catalogo` | dona | Títulos e cadeado; sem texto das etapas pagas |
| `GET /v1/pessoal/atlas/jornadas/{slug}/etapas/{ordem}` | dona com direito | 403 amigável sem direito |
| `PUT /v1/pessoal/atlas/progresso/{jornadaId}` | dona | |
| `POST /v1/pessoal/atlas/ia/trilha` | dona | Receita `atlas.trilha` |
| `GET /v1/pessoal/atlas/trilhas` · `GET …/trilhas/{id}` | dona | |

## 7. Segurança e LGPD

- Exportar e apagar (P7). Progresso não aparece para nenhuma igreja.
- Tradução bíblica: o texto dos 94 versículos está numa redação de família Almeida sem edição identificada. Antes de cobrar, decidir a tradução e a licença (T-0003). A IA só trabalha com referências.

## 8. IA

`atlas.trilha`: escolhe e ordena etapas já escritas para o tema, o tempo e os dias que a pessoa pediu. Não escreve estudo novo. Detalhes em `../ia-por-app.md`.

## 9. Critérios de aceite

- [ ] Contagem do seed bate com o HTML (28 jornadas, 127 etapas, 7 crônicas, ou o número que o Founder confirmar com as 70+).
- [ ] O pacote do app não contém texto de etapa paga (busca por uma frase conhecida no bundle).
- [ ] Toda trilha gerada só aponta para etapas existentes e liberadas para a pessoa.

## 10. Pendências

1. Onde estão as outras jornadas (a ficha fala em 70+).
2. Tradução bíblica e licença.
3. Primeira venda: pessoa ou igreja.
4. Nome das Trilhas Kids, para não confundir com o KidsFlow.
