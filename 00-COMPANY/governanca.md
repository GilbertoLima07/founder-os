# Governança · modo APPROVAL

O Founder tem a decisão final sobre estratégia, mudanças críticas e publicações. Alterar este arquivo exige confirmação.

## Precisa de autorização explícita do Founder

| Ação | Exemplos |
|---|---|
| Publicar | deploy, `git push`, merge na principal, envio às lojas |
| Excluir | dados, arquivos, ramos, projetos |
| Credenciais | criar, trocar, revogar chaves, tokens, variáveis de ambiente |
| Banco de produção | migração, SQL, restauração, pausa |
| Dependências | instalar, atualizar, remover pacotes |
| Custos | plano pago, domínio, armazenamento, qualquer cobrança |
| Escopo | mudança estrutural ou funcionalidade fora do aprovado |

A autorização é registrada na tarefa: data, ação autorizada e as palavras do Founder. Vale só para a ação descrita.

**Exceção dos turnos agendados:** nos turnos de `03-OPERATIONS/turno.md`, o Chief of Staff pode fazer push só em ramos `turno/T-XXXX` e abrir PR. Merge continua sendo do Founder, e o resto desta tabela continua exigindo autorização.

## Bloqueado

- Ler arquivos `.env` e configurações de produção com segredos.
- Baixar variáveis de ambiente de provedores.
- Rodar o Claude Code no modo que pula confirmações.

## Revisão independente

Quem faz não aprova o próprio trabalho:

1. Engenheiro implementa em ramo próprio.
2. **Tech Lead** revisa o código e as regras invioláveis do produto.
3. **QA Engineer** verifica com evidência própria.
4. **Security & Privacy** revisa quando a tarefa toca login, permissões, dados pessoais, dados de menores, pagamento ou segredos.
5. **Founder** dá a aprovação final.

## Evidência

Vale saída real de comando, log ou print de tela. O que não foi executado é marcado **Não verificado**, com o motivo.

## Limite destas regras

Elas valem dentro de sessões do Claude Code abertas nesta pasta. Comandos que o Founder roda direto no terminal não passam por elas.
