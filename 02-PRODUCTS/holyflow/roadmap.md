# Roadmap · HolyFlow Labs

**Proposta do Tech Lead na T-0001 (2026-12-11), a partir da arquitetura, do escopo e da revisão de segurança. Aguarda aprovação do Founder.**

**Resumo:** 350 h em 35 semanas, a ~11 h por semana (6 h no Natal e Ano-Novo, 8 h no Carnaval). App nas lojas com o Doxa em maio de 2027, Pessoal em junho, Hope em agosto. Semana 1 = 14/12/2026. Horas são estimativas sem velocidade medida: recalibrar na semana 5.

## Execução

| Faixa | Bloco | Semanas | Horas | Agentes | Depende de |
|---|---|---|---|---|---|
| Contenção | Revogar chaves do Gemini e do Supabase; baixar o backup; congelar o `mannaflow-web`; gitleaks no histórico | 1 | 4 | Founder, devops, security | — |
| Fundação | F1 Monorepo, cópia do código vivo, CI (build, typecheck, gitleaks); corrigir `AGENTS.md` | 1 | 6 | devops | Contenção |
| Fundação | F2 Recuperar o Manna da Vercel para `apps/web` | 2 | 4 | devops | F1 |
| Fundação | F3 Cópia fiel do Atlas; busca do Hope v2 (1 h) | 2 | 2 | devops | F1 |
| Fundação | F4 Inventário do backup num Postgres local | 3 | 3 | backend | Contenção |
| Fundação | F5 Banco novo em SP, migrações do núcleo e do Doxa, RLS fechada | 3–4 | 10 | backend | F1 |
| Fundação | F6 JWKS, ContextoAcesso, `/v1/me`, `[RequerModulo/Papel]`, ProblemDetails, cliente REST tipado | 4–5 | 14 | backend | F5 |
| Lançamento | L0 Contas Apple, Google e Asaas (CNPJ ou D-U-N-S) | 5 | 1 | Founder, devops | — |
| Fundação | F7 Gateway de IA que bloqueia em falha; achados 2, 4, 5, N2–N6 | 6 | 8 | backend | F6 |
| Fundação | F8 Testes de isolamento A×B em todos os endpoints | 6–7 | 8 | backend | F7 |
| Base | B1 Expo 54 → 55 → 56 (precisa de aprovação: dependências) | 7 | 6 | mobile | F1 |
| Base | B2 Login pelo Supabase, sessão cifrada, convite, várias igrejas | 8 | 10 | mobile | F6, B1 |
| Base | B3 Abas, grade de módulos por `/v1/me`, bloqueado e manutenção, versão mínima | 9 | 8 | mobile | B2 |
| Base | B6 Cobrança na API: assinatura, webhook, idempotência, reconsulta, conciliação, carência | 10–11 | 12 | backend | F6, L0 |
| Base | B5 Web: conta, `/assinar` com fatura hospedada, plano da igreja | 11 | 10 | web | B6 |
| Base | B4 Excluir conta, termos e privacidade (N10, N13) | 12 | 5 | mobile | B2 |
| Base | B8 Site com planos e botão Assinar | 12 | 3 | web | B5 |
| Base | B7 Painel no site: trocar e cancelar plano | 12–13 | 5 | web | B5 |
| Doxa | D2 Endpoints do Doxa com DTOs (músicas, cultos, escalas, indisponibilidades) | 13–14 | 14 | backend | F8 |
| Doxa | D1 Mover as 33 telas para `igreja/[id]/doxa` e tirar as cortadas | 14–15 | 8 | mobile | D2, B3 |
| Doxa | D3 Escala com confirmação e push | 15 | 8 | mobile, backend | D1 |
| Pessoal | P9 Parecer sobre as regras da Apple para módulos pessoais pagos | 16 | 2 | product-strategist, devops | — |
| Doxa | D4 Modo Palco offline | 16 | 6 | mobile | D1 |
| Doxa | D6 Painel com próximo culto e minhas escalas | 16 | 3 | mobile | D1 |
| Doxa | D7 Testes ponta a ponta, dependências (N12), correções | 17 | 10 | mobile, backend | D3–D6 |
| Lançamento | L1 Produção (Supabase pago, Railway, Vercel), EAS, teste fechado com piloto, fichas, revisão das lojas | 18–20 | 22 | devops | D7 |
| Lançamento | Reserva da fase 1 | 19–20 | 8 | — | L1 |
| Pessoal | P1 Manna em `/pessoal` sobre a conta única e a API | 21 | 10 | web, backend | G4 |
| Pessoal | P3 Atlas extraído para JSON e carregado no banco; amostra lida pelo Founder | 22 | 6 | backend | F3 |
| Pessoal | P2 Migrar usuários do Manna (se existirem) | 22 | 4 | backend | P1 |
| Pessoal | P4 Catálogo do Atlas e progresso na web | 23 | 10 | web | P3 |
| Pessoal | P5 Manna e Atlas na aba Pessoal do app | 24 | 10 | mobile | P4, P9 |
| Pessoal | P8 Doxa pessoal: repertório próprio e `/v1/me/escalas` | 25 | 8 | backend, mobile | P9 |
| Pessoal | P6 Lembrete diário | 25 | 3 | mobile | P5 |
| Pessoal | P7 Exportar e apagar dados | 26 | 4 | backend | P5 |
| Lançamento | L2 Release do Pessoal e domínio da web | 26 | 4 | devops | P7 |
| Hope + Soul | H1 Bases legais, Evolution × API oficial do WhatsApp, verificação na Meta | 26–27 | 4 | security, Founder | — |
| Hope + Soul | H2 API do Hope sobre o ContextoAcesso; N4 e N5 | 27–28 | 14 | backend | H1 |
| Hope + Soul | H3 Check-in por QR com consentimento e anti-robô | 28 | 6 | backend | H2 |
| Hope + Soul | H4 Módulo Hope no app (visitantes, cuidado) | 29–30 | 14 | mobile | H2 |
| Hope + Soul | H5 Jornada no WhatsApp, textos editáveis, "SAIR" | 30–31 | 16 | backend | H1, H2 |
| Hope + Soul | H6 Retenção automática de 30 dias | 31 | 3 | backend | H5 |
| Hope + Soul | H7 Painel do Hope | 32 | 4 | mobile | H4 |
| Hope + Soul | H8 Soul mínimo (pelo gateway, com aprovação do admin) | 32 | 6 | backend, mobile | F7 |
| Hope + Soul | H9 Isolamento do Hope e piloto em 3 igrejas | 33 | 8 | backend | H3–H8 |
| Lançamento | L3 Release do Hope | 33–34 | 4 | devops | H9 |
| Hope + Soul | Reserva do Hope | 34 | 6 | — | H9 |
| Kids | Descoberta com igrejas pagantes, sem código | 35 | 3 | product-strategist | G6 |
| Zelo | Descoberta com igrejas pagantes, sem código | 35 | 3 | product-strategist | G6 |

**Total: 350 h.** Contenção 4 · Fundação 55 · Base 59 · Doxa 49 · Lançamento 39 · Pessoal 57 · Hope + Soul 81 · Kids 3 · Zelo 3. Nenhuma semana passa de 11 h.

## Portões

| Portão | Fim da semana | Critério |
|---|---|---|
| G0 Contenção | 1 · 20/12/2026 | Prints das duas chaves revogadas; backup baixado (tamanho e hash) ou registrado como impossível; relatório do gitleaks; `mannaflow-web` congelado |
| G1 Fundação | 7 · 31/01/2027 | Testes A×B 100% verdes; endpoints públicos = lista da regra 6; zero `From<T>`; CI verde com gitleaks em zero; Manna com build local igual à produção |
| G2 Base | 13 · 14/03/2027 | Igreja de teste assina no sandbox do Asaas e o Doxa libera no app em menos de 1 min; webhook repetido não duplica; 3 contas veem a grade certa; zero preço ou URL de compra no app; excluir conta funciona |
| P9 Apple | 16 · 04/04/2027 | Parecer escrito sobre as regras 3.1.1 e 3.1.3 no Brasil. Se inconclusivo: Doxa pessoal, Manna pago e Atlas pago ficam fora do iOS |
| G3 Doxa | 17 · 11/04/2027 | Prints em aparelho real: montar culto, escalar, confirmar por push, Modo Palco em modo avião; testes verdes; QA aprovado |
| G4 Lançamento 1 | 20 · 02/05/2027 | App aprovado nas duas lojas; 5 igrejas piloto com o 1º culto montado; checklists de Lojas e Pagamentos do Security assinados |
| G5 Pessoal | 26 · 13/06/2027 | Conteúdo pago fora do pacote do app; mesmo progresso no app e na web; exportar e apagar; iOS conforme o P9 |
| G6 Hope | 34 · 08/08/2027 | Parecer do Security; check-in em menos de 60 s; "SAIR" respeitado; retenção de 30 dias executada; nenhum pedido de oração enviado ao Groq; 3 igrejas no piloto |

Portões técnicos liberam a fase seguinte. Métricas comerciais (igrejas ativas, contas, assinaturas) viram pontos de revisão do Founder, sem travar o plano.

## Mudanças em relação à proposta do PM

- Contenção, Fundação e Lançamento entram com 98 h que não estavam previstas.
- Doxa cai de 110 h para 49 h: as telas e a API já existem e as funções cortadas saem.
- **Doxa pessoal (músico avulso) sai da fase 1 e vai para o Pessoal (P8)**, atrás do parecer da Apple. A D-0004 continua valendo; muda só o momento. Precisa do aceite do Founder.

## Cortar primeiro se o tempo apertar

1. B7 painel no site (−5 h)
2. Kids e Zelo (−6 h)
3. Soul, H8 (−6 h)
4. Atlas, P3, P4 e parte do P5 (cerca de −20 h)
5. Painel do Hope, H7 (−4 h)

Nunca cortar: contenção, F7, F8, excluir conta, idempotência do webhook.

## Expo

Vale o SDK 54 (o do código). Subir para o 56 no B1, antes de mexer nas telas.

## Riscos de prazo

Velocidade não medida; prazos de terceiros (teste fechado de 14 dias no Google Play, revisão da Apple, CNPJ ou D-U-N-S, Asaas, Meta); testes começam do zero; Páscoa (28/03/2027) na semana 15, no meio do Doxa; Hope depende do advogado.
