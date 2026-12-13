# D-0016 · Gateway de IA único, com receitas versionadas e resultado sempre como rascunho

| Campo | Valor |
|---|---|
| Produto | HolyFlow Labs |
| Data | 2026-12-13 |
| Proposta por | software-architect, com o security-privacy-engineer (T-0005) |
| Status | Proposta |
| Aprovação do Founder | (pendente) |

## Contexto

O Founder quer pelo menos uma função de IA que gera algo em cada app (T-0005). Hoje o Groq é chamado de três lugares (`AIService.cs:25`, `SoulController.cs:58`, `RadarController.cs:241`), só dois passam pelo limite, o limite libera quando falha (achado 6) e o `AIController` aceita chamadas anônimas (achado 2, N4). O Radar mandava pedido de oração ao Groq (N5). Com sete funções novas, repetir esse padrão multiplica os riscos.

## Decisão

- Um único `GatewayIa` na API é o único código que chama um provedor de IA. Os módulos chamam o gateway; o app nunca fala com o provedor.
- Cada função é uma **receita** versionada no monorepo (`apps/api/Ia/Receitas/`): instrução, modelo, limites, esquema JSON da saída e a **lista de campos que podem ir ao modelo**. Nome, contato, pedido de oração e dado de criança não entram em lista nenhuma.
- A cota por espaço e por função é consumida antes da chamada, por função atômica do banco, e **nega quando não dá para conferir**.
- Toda saída é validada (esquema e regra de negócio) e volta como **rascunho** que uma pessoa aprova. Nenhuma ação automática (enviar, escalar, publicar) sai do texto da IA.
- `ia_funcoes.status` desliga uma função sem nova versão do app.
- O modelo só recebe e devolve **referências** bíblicas, nunca o texto dos versículos.

Detalhes: `02-PRODUCTS/holyflow/camada-ia.md`.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Cada módulo chama o Groq como hoje | É o padrão que gerou os achados 2, 6, N4 e N5 |
| App chama o provedor direto com chave pública | Chave exposta, sem cota, sem minimização |
| Conteúdo gerado pela IA na hora para o leitor (Manna, Atlas) | Risco teológico e de fato inventado sem revisão; no Manna, custo por leitor sem necessidade |

## Consequências

- Boas: um lugar para auditar dados enviados, custo e falhas; trocar de provedor é configuração; teste automático confere cada receita.
- Custos e riscos: 8 h de gateway antes da primeira função (já era o F7 da T-0001, na v1.1); latência de 3 a 10 s por chamada, por isso o estado "pensando" na tela; retenção de dados no Groq **Não verificado**.
