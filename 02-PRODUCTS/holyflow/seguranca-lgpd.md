# Segurança e LGPD · HolyFlow Labs

**Revisão do Security & Privacy Engineer na T-0001 (2026-12-11).** Código lido em `louveflow-pro`, commit 1084318, só leitura. Nada foi corrigido.

**Resumo:** 6 riscos críticos bloqueiam qualquer produção. O pior não estava no levantamento: regras do banco liberam a qualquer pessoa, sem login, ler e escrever dados de visitantes de todas as igrejas.

## Achados

| # | Achado | Onde | Gravidade | Bloqueia |
|---|---|---|---|---|
| 1 | Chave do Gemini no repositório; já rodou no navegador, tratar como vazada | `ANTIGRAVITY_PROMPT.md:16, :454` | Crítico | Sim |
| 2 | `AIController` inteiro `[AllowAnonymous]`; `/api/ai/setlist` lê o token sem conferir assinatura | `AIController.cs:13, :174-177` | Crítico | Sim |
| 3 | Setlists sem login, `igrejaId` pela URL, DELETE por id de qualquer igreja; entidade na entrada | `SetlistController.cs:8-10, :19-60` | Crítico | Sim |
| N1 | Regras `TO public USING(true)` em visitantes, jornada, Soul, uso de IA, convites, membros pendentes, indisponibilidades; chave pública dentro do app | `schema_v2/v4/v9/v12.sql`, `mobile/src/api/supabase.ts` | Crítico | Sim |
| 4 | Erro devolve stack trace e mensagem interna | `Program.cs:115`, controllers | Alto | Sim |
| 5 | `From<T>()` e chave mestra (service role) que ignora as regras por linha | vários, `SupabaseService.cs:37-79` | Alto | Sim |
| 7 | Código fora do GitHub; banco pausado | — | Alto | Sim |
| N2 | Papéis não checados: qualquer membro aprova/remove membros, edita a igreja; pendente recebe token antes da aprovação | `MembrosController`, `IgrejaController`, `AuthController.cs:149-176` | Alto | Sim |
| N3 | Escala aceita qualquer culto de qualquer igreja | `CultosController.cs:97-118` | Alto | Sim |
| N4 | Sem login, descobre-se a igreja de alguém (convicção religiosa) | `MembrosController.cs:486-525`, `CheckinController.cs:186-197` | Alto | Sim |
| N5 | Check-in sem consentimento; pedido de oração vai ao Groq; id de igreja fixo no código | `CheckinController.cs:123-215`, `RadarController.cs` | Alto | Sim |
| 6 | Limitador de IA libera quando falha e conta antes de registrar | `RateLimitIAService.cs:62-79` | Médio | Não |
| N6 | Limite de taxa global, não por pessoa; login sem limite | `Program.cs:87-98` | Médio | Não |
| N7 | Convites fracos (5 caracteres, sem expirar) | `IgrejaController.cs`, `HopeFlowConvitesController.cs` | Médio | Não |
| N8 | Entrada sem escape em consulta feita com a chave mestra | `HopeFlowAuthController.cs:130`, `SupabaseService.cs:471` | Médio | Não |
| N9 | Três lugares emitem token; papel e plano no token por 24 h | Auth, Convites, HopeFlowAuth | Médio | Não |
| N10 | Sem exclusão nem exportação de conta (exigido pela Apple e prometido na política) | — | Médio | Sim, para a loja |
| N11 | Firebase pode publicar a raiz do repositório | `firebase.json:3` | Médio | Não |
| N12 | Dependências do app: 3 críticas, 19 altas | `mobile/` | Médio | Não |
| N13 | Tela promete "50% de desconto" que não existe | `cancel-subscription.tsx:55-65` | Baixo | Não |
| N14 | Config antiga do Firebase em pastas legadas | `temp_restore/`, `unzipped_stable/` | Baixo | Não |

## Remediação do segredo, nesta ordem

1. Founder revoga a chave do Gemini (não é mais usada).
2. Conferir uso e cobrança da chave no período.
3. Varrer o histórico completo com gitleaks numa cópia separada; revogar tudo o que aparecer.
4. Ao restaurar o Supabase, gerar chaves novas e revogar as antigas (por causa do N1).
5. Trocar o valor por placeholder e reescrever o histórico (git filter-repo); `push --force` só com aprovação.
6. Prevenção: gitleaks antes de cada commit; segredos só no Railway e na Vercel.
7. Confirmar que nenhuma cópia ou `.env` ficou no notebook corporativo devolvido.

## Controles exigidos pela direção aprovada

- **Conta única (D-0002):** 2FA para admins e equipe do Kids; JWT do Supabase validado por JWKS com emissor e audiência; papel e igreja só de `app_metadata` ou do banco, nunca `user_metadata`; juntar contas só com e-mail verificado.
- **Pessoa em várias igrejas (D-0004):** igreja ativa escolhida e conferida a cada chamada em `membros(pessoa, igreja, papel, status)`, com regras por linha por `auth.uid()`. A regra inviolável 3 precisa ser reescrita. Dados pessoais nunca visíveis à igreja.
- **Direitos de acesso:** tabela no servidor, negada por padrão, conferida a cada chamada (cache de no máximo 5 min), nunca no token. Definir o que acontece quando o plano cai.
- **App com módulos (D-0003):** cada rota confere direito e papel; OTA assinadas; `EXPO_PUBLIC` é público.
- **Webhooks Asaas:** token do header comparado em tempo constante, IPs do Asaas, idempotência por id do evento, reconsultar o pagamento antes de liberar, conciliar por `externalReference`, estorno revoga o direito.
- **Evolution API:** não oficial, risco de banimento do número; avaliar a Cloud API oficial do WhatsApp.
- **Groq:** dados saem do Brasil; nunca enviar pedido de oração nem dados de crianças; limitador bloqueia quando falha.

## LGPD

- A igreja é **controladora** de Doxa, Hope, Soul, Kids e Zelo; a HolyFlow é **operadora** (contrato de operação no aceite). A HolyFlow é controladora da conta, do Manna, do Atlas e do repertório do músico avulso.
- Suboperadores fora do Brasil (Supabase, Railway, Vercel, Groq, Resend): transferência internacional.

| Mundo | Base legal provável | Retenção sugerida |
|---|---|---|
| Doxa | Execução de contrato; pode haver músicos menores | Enquanto durar o vínculo |
| Hope | Consentimento destacado e registrado; pedido de oração opcional, consentimento separado, só papel pastoral, nunca à IA | 30 dias de WhatsApp, depois apagar ou anonimizar |
| Kids | Art. 14: consentimento de um responsável; alergia é dado de saúde; retirada só com código de uso único; acesso registrado | A definir com advogado |
| Zelo | Contrato ou legítimo interesse | Enquanto durar o vínculo |
| Manna e Atlas | Contrato; exportar e apagar no app | Até a exclusão da conta |

Logs de acesso: 6 meses (Marco Civil). WhatsApp: opt-in explícito e saída por "SAIR".

**Para advogado:** ser membro de igreja já é dado sensível (art. 11)? O ECA Digital (em vigor desde 17/03/2026) se aplica ao Kids? Retenção do check-in do Kids? Precisa de encarregado e de RIPD para Kids e Hope? Quem é o controlador antes do CNPJ?

## Obrigatório por fase

| Antes de | Itens |
|---|---|
| Religar o banco | Remediação 1–4; remover todas as regras `USING(true)`; regras por linha em todas as tabelas |
| Núcleo, conta e Doxa | Achados 2–5, N2, N3, N6, N9; JWT do Supabase; tabelas de membros e direitos; erro sem detalhe |
| Lojas | N10; política revisada; nenhum preço ou link de compra; N13 |
| Pagamentos | Controles do webhook; chave do Asaas só em variável de ambiente |
| Manna e Atlas | Exportar e apagar; isolamento total da igreja |
| Hope | N4, N5; consentimento; retenção automática de 30 dias; anti-robô no QR; decisão sobre a Evolution |
| Kids | Parecer do advogado, RIPD, consentimento do responsável, retirada segura, 2FA, registro de acessos |

## Não verificado

Histórico completo do GitHub (cópia local rasa); regras ativas no banco pausado; se o Firebase serve o `ANTIGRAVITY_PROMPT.md`; regras do Firestore; pacotes .NET; código de Manna, Atlas, Hope v2; variáveis do Railway; retenção de dados do Groq.
