# Ficha · HolyFlow Labs

| Campo | Valor |
|---|---|
| Status | Em arquitetura (nada em construção até a aprovação do plano) |
| Repositórios | `GilbertoLima07/louveflow-pro` (DoxaFlow mobile + API .NET + schemas), `GilbertoLima07/holyflow-landing` (site) |
| Produção | holyflowlabs.com.br · manna.holyflowlabs.com.br (Vercel `mannaflow-web`) |
| Público | Igrejas evangélicas brasileiras (B2B) e cristãos individualmente (B2C) |
| Modelo de receita | Assinatura por igreja (planos Grátis / Equipe / Ministério / Igreja Grande) e módulos pessoais; teto de "uma assinatura de streaming" por plano |
| Horas do Founder por semana | 10 a 12 |
| Plano de referência | Doc "HolyFlow Labs — Arquitetura e plano dos apps" (claude.ai/artifact/U7w9zfd7WFMYMh3XXhHx45), de 2026-12-11, a ser refeito pelo squad |

## Em uma frase

Ecossistema de tecnologia ministerial: um app e uma conta para a igreja inteira, com um mundo para cada ministério.

## Mundos

| Mundo | O que faz | Cliente | Onde vive (decisão D-0003) | Estado do código |
|---|---|---|---|---|
| DoxaFlow | Gestão de louvor: repertório, cultos, escalas, Modo Palco | Igreja; também músico avulso (D-0004) | Módulo do app HolyFlow | 33 telas em `louveflow-pro/mobile`, API pronta |
| HopeFlow | Recepção de visitantes e jornada de 30 dias no WhatsApp | Igreja | Módulo do app; visitante usa QR no navegador | API pronta; app v2 fora do GitHub |
| SoulFlow | Identidade e branding da igreja com IA (dentro do Hope) | Igreja | Dentro do módulo Hope | API pronta |
| KidsFlow | Ministério infantil | Igreja | Módulo do app (fase 4) | Só conceito |
| ZeloFlow | Voluntários e administração | Igreja | Módulo do app (fase 4) | Só conceito |
| MannaFlow | Devocional diário de porção única | Pessoa | Área "Pessoal" do app + web | PWA no ar; código recuperável da Vercel |
| AtlasFlow | Jornadas de estudo bíblico (70+ escritas) | Pessoa | Área "Pessoal" do app + web | HTML único, fora do GitHub |

## Identidade

Marca-mãe em fundo preto (#08090C / #101218), azul ftalo (#13318C → #2555C4 → #4C9BE8) e ouro (#D2AC47, só como aresta). Cada mundo tem sua cor: Doxa #00E7C4, Hope #FFB323, Soul #A78BFA, Manna #FDE68A, Atlas #7C86FF, Zelo #34D399, Kids #5B9DFF. Ícones de app em estilo vidro no Figma (arquivo `ePi2ETKpOtxj3uxWEZ4imr`).

## Documentos

- `arquitetura.md` · regras invioláveis, estado atual e achados
- `roadmap.md` · fases e portões (proposta, a revisar)
- `camada-ia.md` · gateway de IA compartilhado (proposta, T-0005)
- `ia-por-app.md` · uma função de IA por mundo e quando entra (proposta, T-0005)
- `modulos/` · arquitetura de Hope + Soul, Manna, Atlas, Kids e Zelo (proposta, T-0005)
- `funcoes-ineditas.md` · análise de mercado e funções inéditas por app (proposta, T-0005)
