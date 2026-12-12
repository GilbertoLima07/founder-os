# D-0013 · Banco fechado: clientes só usam o Supabase para login; dados só pela API

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-11 |
| Proposta por | software-architect (T-0001) |
| Status | Aceita |
| Aprovação do Founder | 2026-12-12, no chat do canal, 11h03 de Brasília: "Aprovo as quatro" (resposta à pergunta do HQ `ev-20261212-0010` sobre D-0007, D-0009, D-0010 e D-0013) |

## Contexto

A API usa a chave secreta (ignora RLS) e o isolamento é feito em C#. Mesmo assim, os schemas abriram políticas `USING (true)` para o público em tabelas de visitantes e membros, e o app carrega a chave pública. O app atual já só usa o Supabase para senha (`reset-senha.tsx:45`, `login.tsx:44`). A regra 1 proíbe `Client.From<T>()` e manda usar REST.

## Decisão

- RLS ligada em todas as tabelas, **nenhuma política** para `anon` e `authenticated`, privilégios dessas funções revogados no schema de negócio.
- App e web usam o Supabase só para Auth. Nenhum `supabase.from(...)` ou Realtime nos clientes (chat do Doxa por consulta periódica à API, como já é hoje).
- A API acessa por um cliente REST tipado registrado no `IHttpClientFactory`, e operações que precisam de transação viram funções do banco chamadas por RPC. O pacote `Supabase` sai do projeto.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Clientes lendo o banco com RLS por igreja | Duas camadas de regra para manter em sincronia; foi o caminho das políticas abertas |
| Npgsql/Dapper direto da API | Mais rápido e com transações, mas muda a regra 1 e a forma que o Founder já opera; reavaliar se o REST virar gargalo |

## Consequências

- Boas: uma chave pública vazada não lê nada; um só lugar para auditar.
- Custos e riscos: tempo real (chat, escala) fica por consulta periódica; se virar necessidade, rever com uma ADR.
