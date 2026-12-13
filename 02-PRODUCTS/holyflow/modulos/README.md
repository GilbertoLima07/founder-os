# Módulos · arquitetura por mundo

**T-0005 (2026-12-13), proposta do software-architect.** Cada arquivo segue o padrão da `arquitetura-alvo.md`: o que o módulo faz, dados, quem acessa, rotas no app, endpoints na API, integrações, segurança e LGPD, função de IA e fase. Tudo herda o núcleo já decidido: espaço como unidade de isolamento (D-0009), direitos por `/v1/me` (D-0010), banco fechado e dados só pela API (D-0013), regras invioláveis da seção 11.

| Mundo | Arquitetura | Situação |
|---|---|---|
| Doxa | `arquitetura-alvo.md` (núcleo), `T-0002/esquema-banco-v1.md` e o código do `louveflow-pro` | Já tinha. Entra no piloto de março |
| Hope + Soul | `hope-soul.md` | **Nova.** Reconstruído como módulo (D-0014) |
| Manna | `manna.md` | **Nova** |
| Atlas | `atlas.md` | **Nova** |
| Kids | `kids.md` | **Nova** (reservada; sem código até a descoberta) |
| Zelo | `zelo.md` | **Nova** (reservada; sem código até a descoberta) |

Camada de IA de todos: `../camada-ia.md`. Funções por app: `../ia-por-app.md`.

Nada aqui muda a T-0002: o piloto de 08/03/2027 continua só com o Doxa.

## Peças que os módulos compartilham

| Peça | Usada por | Onde |
|---|---|---|
| Motor de escala (vagas, pessoas, indisponibilidades, confirmação) | Doxa, Zelo, Kids (escala de professores) | `apps/api/Compartilhado/Escala/` |
| Notificações push (Expo) | Todos | `apps/api/Compartilhado/Notificacoes/` |
| Envio de WhatsApp | Hope (jornada), Kids (chamar o responsável, depois) | `apps/api/Compartilhado/WhatsApp/` |
| Gateway de IA | Todos | `apps/api/Ia/` |
| Consentimentos e auditoria | Hope, Kids, Zelo | tabelas do núcleo |
| Conteúdo versionado (D-0015) | Manna, Atlas, Kids (aulas salvas) | `conteudo/` e tabelas de conteúdo |
