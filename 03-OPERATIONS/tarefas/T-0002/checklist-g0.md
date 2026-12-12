# T-0002 · Checklist do portão G0 (20/12/2026)

A semana 1 fecha quando cada linha tiver a evidência real anexada à T-0002. O que faltar fica marcado **Não verificado** e vai para a semana 2 com dono.

| # | Item | Evidência aceita | Quem | Status |
|---|---|---|---|---|
| 1 | Chave do Gemini revogada | Print da lista de chaves sem ela, sem mostrar valores | Founder | Pendente |
| 2 | Uso e cobrança da chave do Gemini no período conferidos | Print da tela de uso ou do relatório de faturamento | Founder | Pendente |
| 3 | Chave secreta do Supabase revogada (e segredo JWT antigo, se a chave era `eyJ…`) | Print das telas de chaves, sem valores | Founder | Pendente |
| 4 | Backup do banco baixado, ou registrado como impossível | Nome, tamanho e sha256 do `.backup`; ou print + registro na T-0002 | Founder | Pendente |
| 5 | Arquivos do Storage baixados (cada bucket) | Lista de buckets com número de arquivos e tamanho | Founder | Pendente |
| 6 | `mannaflow-web` sem publicação automática | Print de **Settings > Git** no Vercel | Founder | Pendente |
| 7 | Tipo das contas decidido: opção C | Registrado na T-0002 (chat de 12/12) | Founder | Feito |
| 7b | Cadastro da Google Play como pessoa física enviado | Print do cadastro enviado, sem dados de cartão | Founder | Pendente |
| 7c | Abertura da empresa iniciada (tipo confirmado com o contador) | Tipo escolhido e protocolo ou data prevista | Founder | Pendente (não bloqueia o G0) |
| 8 | Repositório privado `holyflow` criado | Link do repositório e print da visibilidade "Private" | Founder (sessão presente) | Pendente |
| 9 | gitleaks no histórico completo do `louveflow-pro` | Relatório (JSON) com o número de achados; cada achado com destino: revogado ou falso positivo | devops + security | Pendente |
| 10 | Monorepo com o código vivo, sem os arquivos com segredo nem o Firebase | Árvore de pastas, log do typecheck, gitleaks zerado no ramo | devops → tech-lead → qa | Pendente |
| 11 | CI verde com build, typecheck e gitleaks | Link e log da execução | devops → qa | Pendente |
| 12 | Manna: 38 arquivos baixados para `apps/web` | Lista dos arquivos; só os nomes das variáveis | devops | Pendente |
| 13 | Atlas em `legado/atlas-original.html` | Commit com o sha256 igual ao de referência em `semana-1.md` | devops | Pendente |

Regras do portão:

- Item 9 com achado sem destino bloqueia o G0.
- Itens 8 a 11 dependem da sessão com o Founder presente (`roteiro-founder-semana-1.md`).
- Quem fez não aprova: devops entrega, tech-lead revisa, qa verifica, security confere os itens 1, 3 e 9, Founder aprova o G0.
