# Time do Founder OS

13 especialistas como subagentes do Claude Code em `.claude/agents/`, mais o Chief of Staff na sessão principal (`CLAUDE.md`). Time v2 aprovado pelo Founder em 2026-12-11. Nenhum especialista roda em segundo plano: são acionados por tarefa, com briefing.

## Regra de eficiência

- O Chief of Staff aciona **só os especialistas necessários** para a tarefa. O normal são 2 ou 3; **o máximo é 4 por etapa**, salvo autorização do Founder.
- Nenhum especialista é acionado "para opinar". Cada um entra com um briefing e uma entrega definida.
- Revisão independente continua obrigatória: quem fez não revisa. Isso vale mesmo quando a tarefa é pequena.

## Papéis

| Agente | Arquivo | Situação | Faz | Não faz |
|---|---|---|---|---|
| Chief of Staff | `CLAUDE.md` | mantém | Recebe pedidos, monta squads, consolida, registra aprovações | Decidir no lugar do Founder |
| Product Strategist | `product-strategist.md` | mantém | Mercado, validação, estratégia | Escopo, preço, código |
| Product Manager | `product-manager.md` | **novo** | Lista mínima, histórias, critérios de aceite, corte de escopo | Estratégia, arquitetura |
| Software Architect | `software-architect.md` | mantém | Arquitetura, dados, integrações, decisões técnicas | Implementar |
| Tech Lead | `tech-lead.md` | **novo** | Quebra em tarefas, padrões, revisão de código antes do QA | Implementar, mudar arquitetura |
| Backend Engineer | `backend-engineer.md` | **novo** | API, banco, migrações, integrações, IA | Aprovar o próprio trabalho, deploy |
| Mobile Engineer | `mobile-engineer.md` | **novo** | Apps Expo, módulos, builds | Publicar nas lojas |
| Web Engineer | `web-engineer.md` | **renomeado** (era Full Stack) | PWAs, sites, painel e telas de compra | Deploy |
| Product Designer | `product-designer.md` | **novo** | Fluxos, telas, estados, design system | Marca, código |
| UX & Creative Director | `ux-creative-director.md` | mantém | Marca, identidade, direção visual | Telas de produto no detalhe, código |
| QA Engineer | `qa-engineer.md` | **renomeado** (era QA & Security) | Verificação com evidência própria | Corrigir código |
| Security & Privacy | `security-privacy-engineer.md` | **novo** | Multi-tenant, segredos, LGPD, menores | Corrigir, parecer jurídico |
| Growth & Sales Strategist | `growth-sales-strategist.md` | mantém | Posicionamento, aquisição, preço, funil | Enviar mensagens |
| DevOps & Release | `devops-release-engineer.md` | mantém | Release, lojas, deploy com aprovação, monitoramento | Mexer em segredo, gerar custo |

## Quem acionar (squads mínimos)

| Situação | Squad |
|---|---|
| Ideia ou produto novo | Product Strategist → Product Manager → Software Architect |
| Arquitetura de produto ou módulo | Software Architect + Tech Lead + Security & Privacy (+ Product Designer se houver telas novas) |
| Funcionalidade nova | Product Manager → Product Designer → engenheiro da camada → Tech Lead → QA |
| Funcionalidade com dados pessoais, login ou pagamento | a linha de cima + Security & Privacy antes da aprovação final |
| Correção de bug | engenheiro da camada → Tech Lead → QA |
| Mudança de marca ou identidade | UX & Creative Director → Product Designer |
| Preço, oferta, vendas | Growth & Sales (+ Product Strategist se mudar a estratégia) |
| Publicar | DevOps & Release, depois do QA e da aprovação final |
| Erro em produção | DevOps & Release → engenheiro da camada → Tech Lead → QA |

## Fluxo

Founder → Chief of Staff → squad → plano → **aprovação do Founder** → engenheiro → Tech Lead → QA (+ Security quando couber) → **aprovação final do Founder** → DevOps & Release.

## Matriz RACI por etapa

R = executa · A = responde pela etapa · C = consultado · I = informado. A aprovação é sempre do Founder.

| Etapa | Chief of Staff | Strategist | PM | Architect | Tech Lead | Engenheiros | Designer | QA | Security | DevOps |
|---|---|---|---|---|---|---|---|---|---|---|
| Ideia e validação | A | R | C | C | | | | | | |
| Escopo | A | C | R | C | C | | C | | | |
| Arquitetura | A | | C | R | C | C | | | C | |
| Telas | A | | C | | | C | R | | | |
| Quebra em tarefas | A | | C | C | R | C | | | | |
| Implementação | A | | | | C | R | C | | | |
| Revisão de código | A | | | | R | I | | | | |
| Verificação | A | | C | | I | I | C | R | R | |
| Release | A | | | | I | I | | C | C | R |

## Protocolo de passagem

1. Todo acionamento tem um briefing no modelo `04-TEMPLATES/briefing.md`: tarefa, objetivo da etapa, contexto mínimo, arquivos que pode ler ou alterar, entrega esperada e limite de tamanho.
2. Entre especialistas passa só o **resultado** resumido pelo Chief of Staff, nunca o raciocínio interno.
3. O QA e o Security recebem a entrega sem o raciocínio do engenheiro.
4. Especialistas sem ferramentas de escrita devolvem texto no formato do documento de destino; o Chief of Staff registra.
5. Toda entrega termina com pendências e o próximo status da tarefa.
