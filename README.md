# Founder OS

Operação de agentes de IA do Founder Gilberto Jr. no Claude Code para idealizar, planejar, construir, testar e lançar produtos digitais.

O Founder decide; o Chief of Staff organiza; 13 especialistas executam dentro de tarefas aprovadas.

## Estrutura

```
founder-os/
├── CLAUDE.md                     Chief of Staff (sessão principal)
├── .claude/
│   ├── settings.json             governança APPROVAL em regras de permissão
│   ├── agents/                   13 especialistas (subagentes)
│   └── skills/                   /iniciar-operacao, /nova-tarefa, /registrar-decisao, /preparar-release
├── 00-COMPANY/                   identidade e governança
├── 01-AGENTS/                    time, quem acionar, RACI, protocolo de passagem
├── 02-PRODUCTS/                  registro de produtos (HolyFlow, EssentiaHub)
├── 03-OPERATIONS/                fluxo, quadro, tarefas, decisões
└── 04-TEMPLATES/                 tarefa, plano, briefing, QA, decisão, release, produto, auditoria
```

## Como usar

**No computador**, com o repositório do produto ao lado:

```
git clone https://github.com/GilbertoLima07/founder-os.git
cd founder-os
claude --add-dir ../louveflow-pro
```

Na primeira vez, aceite a confiança da pasta e confira `/agents` (13 especialistas) e `/permissions` (regras de confirmação).

**Na web ou no celular**, abra uma sessão do Claude Code com este repositório e o do produto.

## Como falar com o Chief of Staff

```
/iniciar-operacao Quero a arquitetura alvo do HolyFlow.
```

Ele cria a tarefa, chama só os especialistas necessários, traz o plano e pergunta se pode executar. Respostas que valem como aprovação: "aprovado", "pode executar", "pode publicar".

## Histórico

- 2026-11-13: versão original (8 papéis), mantida só no computador do Founder.
- 2026-12-11: recriado neste repositório com o time v2 (14 papéis) e a HolyFlow registrada.
