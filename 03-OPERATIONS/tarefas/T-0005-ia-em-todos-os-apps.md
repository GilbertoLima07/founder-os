# T-0005 · IA em todos os apps e arquitetura dos módulos que faltam

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Criada em | 2026-12-13 |
| Pedido do Founder | No chat do canal holyflow-labs, 12/12 às 22h51 de Brasília: "no Doxa, a gente tem algumas funções com IA, que é, por exemplo, você poder jogar um tema ou jogar um versículo e ele monta uma playlist conforme o tema ou versículo que você informou. Isso é o gerar setlist com IA. A ideia é que tenha pelo menos algum botão desses em todos os apps. [...] no Rollflow, a questão das mensagens no WhatsApp, né, a cadência de fluxo. No Soul, a questão da identidade e tudo mais. Então preciso que você faça isso em todos os apps e já monte toda a arquitetura dos apps que estão faltando." |
| Objetivo | Uma função de IA que gera algo em cada mundo, a camada de IA compartilhada e a arquitetura dos mundos que ainda não tinham, sem mexer no plano de março |
| Squad | software-architect (camada de IA e módulos), product-manager (função por app e fase), security-privacy-engineer (dados que nunca vão à IA) |
| Responsável pela execução | software-architect |
| Revisores independentes | Tech Lead (horas e viabilidade, quando cada fase começar) · Founder (é proposta, não código) |
| Arquivos permitidos | `02-PRODUCTS/holyflow/camada-ia.md`, `02-PRODUCTS/holyflow/ia-por-app.md`, `02-PRODUCTS/holyflow/modulos/*`, `02-PRODUCTS/holyflow/ficha.md` (lista de documentos), `03-OPERATIONS/decisoes/D-0016*`, `03-OPERATIONS/decisoes/README.md`, `03-OPERATIONS/quadro.md`, este arquivo |
| Status | Entregue para revisão |

Numeração: a T-0004 foi o mockup do app (registrada só no HQ).

## Critérios de aceite

- [x] Cada mundo (Doxa, Hope, Soul, Manna, Atlas, Kids, Zelo) tem uma função de IA com entrada, saída, lugar do botão, cuidados, custo por chamada e fase.
- [x] Cada mundo sem arquitetura (Hope + Soul, Manna, Atlas, Kids, Zelo) tem a sua no padrão da `arquitetura-alvo.md`.
- [x] Camada de IA única, coerente com D-0007, D-0009, D-0010 e D-0013: tudo passa pela API.
- [x] Nenhuma função entra no piloto de 08/03/2027; nenhuma hora da T-0002 muda.
- [x] Nenhuma API de IA paga foi chamada; nenhuma conta ou chave foi criada.

## Fora do escopo

- Código, banco, chaves, contas.
- Mudar a T-0002 ou o roadmap.
- Preço das cotas (fica com o growth-sales-strategist).

## Riscos

- Retenção e uso de dados no Groq: **Não verificado**. O security confere os termos antes da v1.1.
- Preço por token do Groq: **Não verificado** (a página oficial de preços não mostrou números em 13/12/2026). As funções trazem o consumo em tokens para o cálculo.
- "Rollflow" não aparece em nenhum material; tratado como o HopeFlow (jornada no WhatsApp). Pergunta ao Founder.

## Resultado

- `02-PRODUCTS/holyflow/ia-por-app.md`: uma função por mundo.
- `02-PRODUCTS/holyflow/camada-ia.md`: gateway, receitas, cota, rascunho, cuidados.
- `02-PRODUCTS/holyflow/modulos/`: Hope + Soul, Manna, Atlas, Kids, Zelo.
- `03-OPERATIONS/decisoes/D-0016-gateway-de-ia-com-receitas.md` (Proposta).
- `02-PRODUCTS/holyflow/funcoes-ineditas.md`: análise de mercado e funções inéditas por app, com a vitrine recomendada (pedido do Founder em 13/12).

## Perguntas ao Founder

1. ~~"Rollflow" é o HopeFlow?~~ Sim, confirmado pelo Founder em 13/12.
2. Aceita a D-0016?
3. Atlas: a IA só monta trilhas com etapas já escritas, sem escrever estudo novo?
4. Manna: a oração gerada uma vez por porção e revisada por você antes de liberar?
5. A vitrine de funções inéditas (Domingo Conectado, Prontidão do ensaio, Ponte casa-igreja, Retrospectiva do Vaso, Mapa de dons) entra no mockup como "em breve"?

## Aprovações

| Data | Etapa | Palavras do Founder |
|---|---|---|
| 2026-12-13 | Enviar o ramo e abrir o PR (merge fica com ele) | "Enviar e abrir o PR" |

## Registro de execução

| Data | Quem | O que | Evidência |
|---|---|---|---|
| 2026-12-13 | Chief of Staff | Pedido lido no chat; T-0005 aberta no HQ | HQ `ev-20261213-0001`, `ev-20261213-0002` |
| 2026-12-13 | software-architect | Levantamento: IA já existe no código do Doxa (setlist), Soul e Radar; nenhum material cita "Rollflow" (busca no repositório, no mockup e nos HTMLs do Atlas) | Este arquivo |
| 2026-12-13 | product-manager · software-architect · security | Funções por app, camada de IA, arquitetura dos 5 módulos e D-0016 | Arquivos do Resultado |
| 2026-12-13 | product-strategist · product-designer · growth-sales-strategist | Análise de 15 páginas de apps (louvor, visitantes, devocional, discipulado, kids, voluntários, gestão no Brasil, IA) e funções inéditas por app com diferencial, esforço e demonstração | `02-PRODUCTS/holyflow/funcoes-ineditas.md` |
| 2026-12-13 | Founder | Confirmou que "Rollflow" é o HopeFlow; pediu análise de mercado (Product, UX, Growth) com funções inéditas por app, conceitual, sem mudar o plano de março | Chat, 13/12 02:06 UTC |
