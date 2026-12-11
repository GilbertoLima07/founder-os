# Arquitetura · HolyFlow Labs

## Regras invioláveis

Toda revisão do Tech Lead confere cada uma, uma por linha.

1. Supabase é acessado só por `HttpClient` REST, nunca por `Client.From<T>()`.
2. `Ok()` devolve só DTOs anônimos ou de saída, nunca entidades do banco.
3. Todo endpoint valida o `igreja_id` contra o JWT. O tenant nunca vem da URL ou do corpo.
4. Toda chamada de IA passa pelo `RateLimitIAService` antes do Groq.
5. Nenhum segredo entra no repositório (chaves, tokens, senhas, strings de conexão).
6. Todo endpoint tem `[Authorize]`, salvo os públicos listados um a um (check-in de visitante, webhooks assinados).
7. Nenhuma compra, preço ou link de compra dentro do app (D-0005). Acesso a módulo vem sempre da API.

## Stack atual

| Camada | Tecnologia |
|---|---|
| API | .NET 8 no Railway (`DoxaFlow.API`, já contém o HopeFlow) |
| Banco | Supabase Postgres, projeto "LouveFlow Pro" (us-west-2), **pausado** |
| Mobile | React Native / Expo SDK 54, expo-router, zustand |
| Web | Next.js na Vercel (Manna), HTML estático (site) |
| IA | Groq, Llama 3.3 70B |
| Pagamentos | Asaas (PIX, boleto, cartão) |
| E-mail / WhatsApp | Resend / Evolution API |

## Achados do levantamento de 2026-12-11 (não corrigidos)

| # | Achado | Onde | Gravidade |
|---|---|---|---|
| 1 | Chave do Gemini em texto puro | `louveflow-pro/ANTIGRAVITY_PROMPT.md` | Crítica |
| 2 | 8 rotas de IA sem `[Authorize]` e sem limite por igreja | `AIController` | Crítica |
| 3 | Setlists sem login, `igrejaId` vindo da URL, entidades no `Ok()` | `SetlistController` | Crítica |
| 4 | Middleware de erro devolve stack trace | `Program.cs` | Alta |
| 5 | `From<T>()` em 5 controllers e no `SupabaseService` | vários | Alta |
| 6 | IA sem `RateLimitIAService` | `CultosController` | Média |
| 7 | Código de Manna, Atlas e Hope v2 fora do GitHub; banco pausado | — | Alta |

## Direção aprovada (decisões D-0001 a D-0005)

- Uma conta HolyFlow por pessoa para tudo (D-0002).
- Um app mobile "HolyFlow" com módulos: área "Minha igreja" (Doxa, Hope + Soul, Kids, Zelo, por papel) e área "Pessoal" (Manna + Atlas) (D-0003).
- Assinatura pertence a uma igreja ou a uma pessoa; Doxa também vendido avulso para músicos (D-0004).
- Compra sempre no site; cadeado de módulo visível só para administradores (D-0005).

A arquitetura alvo detalhada é a entrega da tarefa T-0001: `arquitetura-alvo.md` (status **Proposta**, ADRs D-0006 a D-0015). As regras invioláveis acima continuam valendo até o Founder aceitar as ADRs; a proposta de novo texto está na seção 11 de `arquitetura-alvo.md`, e os achados novos N1–N9 estão na seção 1.2.
