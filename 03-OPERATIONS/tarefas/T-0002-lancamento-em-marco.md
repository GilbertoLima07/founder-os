# T-0002 · Plano enxuto: lançar até março de 2027

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Criada em | 2026-12-11 |
| Pedido do Founder | Pelo HQ: "Montem um plano de redução de horas para o lançamento, quero lançar até março/2027" e, no ajuste da T-0001: "preciso que seja reduzido o tempo para lançamento até fev/2027 - março/2027" |
| Objetivo | O menor lançamento real que caiba até 31/03/2027 |
| Squad | product-manager (cortes), tech-lead (horas e calendário), security-privacy-engineer (piso de segurança) |
| Status | Em execução · semana 1 |

## Resultado

**Fevereiro não cabe** sem tirar segurança ou testes: a Play exige 14 dias de teste fechado (conta pessoal) e só o piso de segurança, o Doxa e o preparo das lojas passam de 95 h.

**Março cabe (Opção A):** piloto pago com 5 igrejas no Doxa a partir de **08/03/2027**, Play pública até **24/03**, iPhone pelo TestFlight, App Store pública na 2a quinzena de abril.

| | T-0001 | T-0002 |
|---|---|---|
| Horas até o lançamento | ~200 h | ~143 h (138 h do Tech Lead + ~5 h das correções que o Security exigiu, cobertas pela reserva) |
| Lançamento | 02/05/2027 | piloto pago 08/03, Play pública 24/03 |

## O que muda (proposta do PM, horas do Tech Lead)

- **Sai da v1 e vai para a v1.1 (abril e maio):** cobrança automática pelo Asaas, webhook e painel (B5–B7), Modo Palco offline (D4), painel do músico (D6), App Store pública, Expo 56 (B1), gateway de IA.
- **Sai do build da v1:** IA, Hope, Soul, Radar, Check-in e HopeFlowAuth (controllers fora do build; telas `novo-culto` e `compositor` sem chamadas de IA).
- **Cobrança manual no piloto:** link do Asaas ou PIX, acesso concedido pelo Founder com registro. Webhook antes da 11a igreja ou até 31/05.
- **Para a fase Pessoal:** build do Manna, inventário do backup, parecer da Apple, Doxa pessoal, busca do Hope v2.

## Exigências do Security para liberar o piloto

1. Contenção feita: chaves revogadas e gitleaks no histórico sem achados.
2. Banco novo sem nenhuma regra `USING(true)`, com regras por linha em todas as tabelas (prova: `pg_policies`).
3. Controllers cortados fora do build (prova: lista de rotas; as cortadas respondem 404).
4. Achados 3, 4, 5, N2, N3, N4, N6, N7 e N9 corrigidos, mais a regra global que exige login (`FallbackPolicy`). **Acrescentados ao plano do PM:** achado 3 (setlists), N4 (status revela a igreja) e N7 (convites fracos).
5. Testes A×B e "sem token" automatizados, com log.
6. Exclusão de conta (N10); N13 removido.
7. Aceite com contrato de operação e política revisada; músicos do piloto maiores de 18 ou com consentimento do responsável.
8. Tabela `concessoes` só de acréscimo (igreja, plano, validade, quem concedeu, referência do pagamento), vencimento automático, só o Founder concede, com 2FA; logs de acesso por 6 meses.
9. SDK 54: `npm audit --omit=dev` sem crítica nem alta no app, ou exceção aprovada.

## Semana a semana (Tech Lead; semana 1 = 14/12/2026)

| Semana | Datas | Blocos | Horas |
|---|---|---|---|
| 1 | 14–20/12 | Contenção 4, contas das lojas 1, monorepo 4, Manna baixado 1, Atlas copiado 1 | 11 |
| 2 | 21–27/12 | Build Android no EAS 2, banco novo 4 | 6 |
| 3 | 28/12–03/01 | Banco novo 6 | 6 |
| 4 | 04–10/01 | Núcleo, JWT, `/v1/me` 11 | 11 |
| 5 | 11–17/01 | Núcleo 3, correções de segurança 6, testes 2 · **recalibrar a velocidade** | 11 |
| 6 | 18–24/01 | Testes de isolamento 6, API do Doxa 5 | 11 |
| 7 | 25–31/01 | API do Doxa 7, login 4 · portão G1 | 11 |
| 8 | 01–07/02 | Login 4, grade 4, build iOS 1, concessão manual 2 · **5 igrejas confirmadas** | 11 |
| 9 | 08–14/02 | Concessão manual 2, excluir conta 5, site 1 | 8 |
| 10 | 15–21/02 | **Teste fechado da Play no ar (18/02)** 3, telas do Doxa 8 | 11 |
| 11 | 22–28/02 | Escala com push 8, testes 3 | 11 |
| 12 | 01–07/03 | Testes 7, produção e TestFlight 4 | 11 |
| 13 | 08–14/03 | Lojas 11 · **piloto pago começa** | 11 |
| 14 | 15–21/03 | Reserva 8 (inclui as ~5 h do Security) · Play pública | 8 |
| 15 | 22–28/03 | Livre (Páscoa) | 0 |

Margem até o piloto: praticamente zero. Se, na semana 5, banco e núcleo passarem de 30 h reais, cortar o push da escala (~3 h) e o site (~1 h).

## O que precisa ser verdade

1. Contas das lojas pela **opção C** (escolha do Founder no chat em 12/12, 10h28, depois de saber que ainda não há CNPJ): Google Play como pessoa física agora, aprovada até 07/02, com o teste fechado de 14 dias e 12 testadores a partir de 18/02; Apple como empresa assim que o CNPJ sair, aprovada até o fim de fevereiro para o TestFlight do piloto (semana 12). Antes disso a decisão era empresa para as duas. Pede CNPJ de pessoa jurídica (a Apple manda empresário individual se cadastrar como pessoa física) e D-U-N-S. Pela documentação das lojas (12/12): o teste fechado de 14 dias com 12 testadores é exigido de contas **pessoais** da Play, então a conta de empresa não depende dele para publicar; o piloto continua usando o teste fechado. **Não verificado:** se já existe CNPJ e de que tipo.
2. Asaas aprovado até a semana 9, ou cobrança por PIX direto.
3. 5 igrejas confirmadas até a semana 8, com 12 testadores ativos a partir de 18/02.
4. Aprovações já previstas: revogar as chaves (semana 1), bibliotecas de teste (semana 5), custos de produção (semana 12).
5. **Não verificado:** se o SDK 54 atende hoje as exigências das lojas; se a Apple aceita piloto pago fora do app via TestFlight.

## Para aprovar

- Opção A e os cortes acima.
- G2 reescrito: "acesso concedido à mão libera o Doxa no app; zero preço no app; excluir conta funciona".

## Aprovações

| Data | Etapa | Palavras do Founder |
|---|---|---|
| 2026-12-11 | Plano (Opção A e cortes) | aprovado no HQ |
| 2026-12-12 | Etapa 4 · decisões D1 a D4 da semana 1 | "aprovado" no HQ, sem nota (`aprovacoes/ev-20261211-0020`, 08h41 de Brasília). Lido como a recomendação em D1, D3 e D4. D2 (pessoa física ou empresa) não tem escolha nessa resposta e voltou como pergunta |
| 2026-12-12 | Etapa 4 · D2, tipo das contas das lojas | "aprovado" no HQ com a nota "Empresa" (`aprovacoes/ev-20261212-0003`, 09h55 de Brasília) |
| 2026-12-12 | Etapa 4 · contas das lojas sem CNPJ | No chat, 10h28: "3, pode ser!" (opção C: Google pessoa física agora, Apple empresa depois do CNPJ) |
| 2026-12-12 | Etapa 4 · decisões do banco (D-0007, D-0009, D-0010, D-0013) | No chat, 11h03: "Aprovo as quatro" (resposta à pergunta do HQ `ev-20261212-0010`). Banco novo começa na semana 2, em 21/12 |

## Registro de execução

| Data | Quem | O que | Evidência |
|---|---|---|---|
| 2026-12-11 | Chief of Staff | Pedidos e ajuste lidos no HQ; T-0002 aberta | `pedidos/` e `aprovacoes/ev-20261211-0002` no HQ |
| 2026-12-11 | product-manager | Opção A (128 h); Opção B recusada | Este arquivo |
| 2026-12-11 | tech-lead | Horas revistas para 138 h; calendário semana a semana | Este arquivo |
| 2026-12-11 | security-privacy-engineer | Exigiu achado 3, N4, N7 e registro de concessões | Este arquivo |
| 2026-12-11 | tech-lead | Quebra da semana 1 e 4 decisões para o Founder (turno agendado) | `T-0002/semana-1.md` |
| 2026-12-12 | Chief of Staff | Aprovação D1–D4 validada no HQ; D-0006 aceita; roteiro dos passos do Founder, checklist do G0 e rascunhos do monorepo | `T-0002/semana-1.md`, `T-0002/roteiro-founder-semana-1.md`, `T-0002/checklist-g0.md`, `T-0002/rascunhos-monorepo.md` |
| 2026-12-12 | Chief of Staff | D2 = empresa registrada; roteiro do CNPJ, do D-U-N-S e dos cadastros nas lojas | `T-0002/roteiro-founder-semana-1.md` |
| 2026-12-12 | Chief of Staff | Pedido do HQ "Adiantar o planejamento": esquema do banco da v1 e semana 2 com critérios de aceite (propostas para architect, security e tech-lead) | `T-0002/esquema-banco-v1.md`, `T-0002/semana-2.md` |
| 2026-12-12 | Chief of Staff | D-0007, D-0009, D-0010 e D-0013 aceitas; semana 2 confirmada para começar o banco em 21/12 (nada executado no banco) | `decisoes/`, `T-0002/semana-2.md`, `T-0002/esquema-banco-v1.md` |
