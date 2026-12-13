# Kids · arquitetura do módulo

| Campo | Valor |
|---|---|
| Tarefa | T-0005 |
| Status | **Proposta, reservada.** Sem código até a descoberta com igrejas pagantes e o parecer do advogado |
| Fase | Kids (depois do Hope) |
| Decisões | D-0009 · D-0010 · D-0013 · seção 3.2 da `arquitetura-alvo.md` (criança não tem conta) |
| Cliente | Igreja (controladora); HolyFlow operadora |

## 1. O que faz

Cadastro da família, check-in da criança na sala com código de retirada, check-out só com o código certo, lista da sala para o professor e aviso ao responsável. Mais o preparo da aula com IA.

## 2. Componentes

```
App · igreja/[id]/kids                                  API · módulo Kids
salas · check-in · check-out · famílias · aulas  ─────► FamiliasController
(professor e líder)                                     PresencaController
                                                        AulasController
App do responsável (área "Minha igreja", papel membro):  │
códigos de retirada ativos, aviso "venha à sala"  ◄──────┤ push
                                                        ▼
                                              Postgres: tabelas kids_*, auditoria
```

## 3. Dados

| Tabela | Colunas principais | Regras |
|---|---|---|
| `kids_criancas` | `id`, `espaco_id`, `primeiro_nome`, `sobrenome`, `data_nascimento`, `sala_id`, `observacoes_saude` (cifrada) | Dados mínimos; saúde é dado sensível, cifrada em repouso pela API |
| `kids_responsaveis` | `crianca_id`, `conta_id`, `parentesco`, `pode_retirar` | Responsável tem conta HolyFlow |
| `kids_autorizados` | `crianca_id`, `nome`, `documento_final` (4 dígitos), `valido_ate` | Terceiros autorizados a retirar, com prazo |
| `kids_salas` | `id`, `espaco_id`, `nome`, `faixa_min`, `faixa_max`, `capacidade` | |
| `kids_presencas` | `id`, `espaco_id`, `crianca_id`, `sala_id`, `entrada_em`, `entrada_por`, `codigo_hash`, `saida_em`, `saida_por`, `retirado_por_nome` | Código de uso único, guardado como hash, expira no fim do dia |
| `kids_aulas` | `id`, `espaco_id`, `sala_id`, `data`, `referencia`, `roteiro` (jsonb), `origem` (`manual`, `ia`), `aprovada_por` | Sem nenhum dado de criança |

Consentimento do responsável em `consentimentos` (`titular_tipo = crianca`, `dado_por_conta_id`). Sem consentimento, o cadastro não é salvo.

## 4. Quem acessa

| Papel | Vê | Faz |
|---|---|---|
| `professor_kids` | Lista da própria sala no dia, alergias em destaque | Check-in, check-out, chamar responsável, preparar aula |
| `lider_kids` | Todas as salas, famílias | Cadastro de famílias, salas, aulas |
| Responsável | Os próprios filhos e códigos | Autorizar terceiro, ver presença |
| `admin` | Relatórios agregados | Não vê ficha de saúde sem também ter papel Kids |

Toda leitura de ficha de criança vai para `auditoria`. 2FA obrigatório para os papéis Kids.

## 5. Rotas no app

```
igreja/[igrejaId]/kids/
  index.tsx                salas do dia
  sala/[salaId].tsx        lista, entrada, saída, ✦ Preparar aula
  checkin.tsx              busca família → seleciona criança → gera código
  checkout.tsx             digitar código → confere → registra quem retirou
  familias/index.tsx       (líder)
  familias/[id].tsx        cadastro e consentimento
  aulas/[id].tsx           roteiro revisado
```

## 6. Endpoints

| Método e rota | Acesso | Notas |
|---|---|---|
| `POST /v1/kids/presencas` | `professor_kids`+ | Devolve o código uma vez (mostrado e enviado ao responsável) |
| `POST /v1/kids/presencas/{id}/saida` | `professor_kids`+ | Código errado: 422 e registro da tentativa; 5 erros travam a criança e avisam o líder |
| `GET /v1/kids/salas/{id}/hoje` | `professor_kids`+ | |
| `POST /v1/kids/presencas/{id}/chamar` | `professor_kids`+ | Push ao responsável |
| CRUD `/v1/kids/familias` | `lider_kids` | Consentimento obrigatório |
| `POST /v1/kids/ia/aula` | `professor_kids`+ | Receita `kids.aula` |

## 7. Segurança e LGPD

- Art. 14 da LGPD (consentimento de um responsável) e ECA Digital: parecer do advogado antes de qualquer código (pendência da T-0001).
- RIPD (relatório de impacto) para o módulo.
- Sem fotos de crianças na primeira versão.
- Retenção de presenças: a definir com o advogado.

## 8. IA

`kids.aula`: roteiro de aula a partir da faixa etária e da passagem, **sem nenhum dado de criança**. O alerta de alergia é cruzado com a sala no aparelho, fora da IA. Detalhes em `../ia-por-app.md`.

## 9. Critérios de aceite

- [ ] Zero retiradas sem código válido (teste com código errado, código de ontem, código de outra criança).
- [ ] Sem consentimento do responsável, o cadastro não é salvo.
- [ ] Professor da sala A não vê crianças da sala B; igreja A não vê nada da igreja B.
- [ ] Nenhuma receita de IA recebe campo de `kids_criancas` (teste automático).

## 10. Pendências

1. Descoberta com as igrejas do piloto: como fazem o check-in infantil hoje e quanto pagariam (T-0003).
2. Parecer jurídico.
