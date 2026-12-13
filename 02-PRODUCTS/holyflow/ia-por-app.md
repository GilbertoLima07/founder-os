# Funções de IA por app · HolyFlow Labs

| Campo | Valor |
|---|---|
| Tarefa | T-0005 |
| Autores | product-manager (função e fase), software-architect (entrada, saída, receita), security-privacy-engineer (cuidados) |
| Data | 2026-12-13 |
| Status | **Proposta** |
| Pedido do Founder | "A ideia é que tenha pelo menos algum botão desses em todos os apps. Então algum vai ter uma função que a IA gera automaticamente alguma coisa." |
| Plano de março | Sem mudança. Nenhuma função entra no piloto de 08/03/2027: a T-0002 tirou a IA do build da v1. A primeira (Doxa) é da v1.1 |

Como tudo passa pelo servidor: `camada-ia.md`. Arquitetura dos mundos que ainda não tinham: `modulos/`.

## Sobre o "Rollflow"

O nome não aparece em nenhum material: repositório `founder-os` (busca por "rollflow" e variações), mockup, os dois HTMLs do Atlas e as memórias do canal. A função que o Founder descreveu, a cadência de mensagens no WhatsApp, é a **jornada de 30 dias do HopeFlow**. Este documento trata "Rollflow" como o Hope. **Para o Founder confirmar.**

## Resumo

| Mundo | Botão (verbo na tela) | A IA gera | Entra quando |
|---|---|---|---|
| **Doxa** | ✦ Sugerir setlist | Setlist ordenada do repertório da igreja a partir de um tema ou versículo | v1.1 (abril/maio 2027), primeira função |
| **Hope** ("Rollflow") | ✦ Gerar jornada | Cadência de 30 dias de mensagens de WhatsApp, com dias, horários e textos | Fase Hope (com o módulo) |
| **Soul** | ✦ Gerar identidade | Tom de voz, boas-vindas, frase-síntese e guia de palavras da igreja | Fase Hope (Soul mínimo, H8) |
| **Manna** | ✦ Transformar em oração | Uma oração curta e duas aplicações para o dia a partir da porção | Fase Pessoal |
| **Atlas** | ✦ Montar minha trilha | Trilha sob medida montada com as etapas já escritas do catálogo | Fase Pessoal |
| **Kids** | ✦ Preparar aula | Roteiro de aula por faixa etária: história, atividade, pergunta e versículo para decorar | Fase Kids (depois da descoberta) |
| **Zelo** | ✦ Gerar escala do mês | Escala de voluntários equilibrada, lendo pedidos escritos em texto livre | Fase Zelo (depois da descoberta) |

Em todos: o resultado volta como **rascunho**, a pessoa revisa e aprova, nada sai sozinho.

---

## Doxa · Sugerir setlist

| | |
|---|---|
| **Onde fica o botão** | Em "Novo culto", ao lado do campo de tema ("Sugerir com IA"), e no estado vazio da setlist de um culto ("Setlist vazia → Sugerir com IA"). Já desenhado no mockup |
| **Quem pode** | Papéis `dono`, `admin`, `lider_louvor` |
| **Entra** | Tema da pregação **ou** referência bíblica (até 200 caracteres), tipo do culto (celebração, ceia, família…), número de músicas (3 a 8). Do banco: repertório do espaço com id, título, tom, BPM, etiquetas, vezes tocada nos últimos 60 dias; DNA musical (proporção de etiquetas), se houver |
| **Não entra** | Letras, cifras, nomes de músicos, escala |
| **Sai** | Lista ordenada de `{ musica_id, tom_sugerido, papel_no_culto (abertura, adoração, ministração, final), motivo (até 120 caracteres) }` e uma frase de "fio condutor" do culto |
| **Validação** | Todo `musica_id` existe no repertório do espaço; sem repetição; tom dentro dos 12 tons; quantidade pedida |
| **Ações** | Usar e criar o culto · Outra sugestão · Trocar uma música (abre o repertório na posição) |
| **Cuidados** | Versículo só como referência (o modelo não recebe nem devolve o texto); a música sugerida vem só do repertório, então não há música inventada; evita repetir o que tocou nos dois últimos domingos |
| **Custo por chamada** | ~4.000 tokens de entrada (repertório de 150 músicas) e ~600 de saída. Preço: **Não verificado** |
| **Cota proposta** | Equipe 30/mês · Ministério 60 · Igreja Grande 150 · Grátis 3 |
| **Fase** | v1.1, junto com o gateway (IA0 a IA2 em `camada-ia.md`). Já existe código (`AIService`, `/api/ai/setlist`), mas é reescrito sobre o gateway por causa dos achados 2 e N4 |
| **Depois** | DNA musical, compositor e cifra por IA (já no código, cortados do v1) entram como receitas novas quando o Founder decidir |

## Hope ("Rollflow") · Gerar jornada

| | |
|---|---|
| **Onde fica o botão** | Hope → Jornada → "✦ Gerar jornada". Também no primeiro acesso do módulo, quando a igreja ainda não tem jornada |
| **Quem pode** | `dono`, `admin`, `cuidado` |
| **Entra** | Perfil de acolhimento escolhido (primeira visita, família com crianças, jovem, retorno), dias e horários dos cultos, próximos eventos abertos (nome e data), canais de contato da igreja que a igreja quer divulgar, e o tom de voz do Soul (se aprovado) |
| **Não entra** | **Nenhum dado de visitante.** A jornada é um modelo com marcadores (`{primeiro_nome}`, `{proximo_culto}`), preenchidos no envio, fora da IA. Pedido de oração nunca (portão G6) |
| **Sai** | 6 a 8 passos `{ dia (1–30), horario, objetivo (boas-vindas, convite, cuidado, evento, pesquisa), texto (até 400 caracteres, com marcadores) }`, e o texto de saída "Responda SAIR para não receber mais" no primeiro passo |
| **Validação** | Dias crescentes dentro de 1–30; nenhum passo antes de 24 h depois do check-in, exceto o dia 1; horários entre 8h e 20h; marcadores só da lista; o aviso de SAIR presente; sem links |
| **Ações** | Revisar passo a passo · Editar texto · Gerar outro texto só para um passo · Ativar jornada (só admin) |
| **Cuidados** | WhatsApp: a cadência respeita as regras de mensagens da Meta se for a API oficial (decisão H1); a IA não decide envio, só o texto e o ritmo; opt-out sempre no primeiro passo |
| **Custo por chamada** | ~1.500 tokens de entrada e ~2.000 de saída |
| **Cota proposta** | 10/mês por igreja (é um trabalho de configuração, não de uso diário) |
| **Fase** | Fase Hope, junto com H5 (jornada no WhatsApp). +6 h estimadas |

## Soul · Gerar identidade

| | |
|---|---|
| **Onde fica o botão** | Hope → Soul → depois do questionário: "✦ Gerar identidade" (o questionário já está no mockup) |
| **Quem pode** | `dono`, `admin` |
| **Entra** | Respostas do questionário: público principal, cidade e bairro (sem endereço), três palavras que descrevem a igreja, como a igreja não quer soar, versículo-tema (referência), estilo de culto |
| **Sai** | `{ tom_de_voz (3 adjetivos e uma frase), boas_vindas (até 300 caracteres), frase_sintese, palavras_usar[], palavras_evitar[], exemplo_mensagem }` |
| **Ações** | Aprovar (vira o tom usado pela jornada do Hope) · Outra versão · Editar |
| **Cuidados** | Nada sai sem o admin aprovar (escopo H8); dado só da igreja |
| **Custo por chamada** | ~1.000 de entrada e ~1.500 de saída |
| **Cota proposta** | 5/mês |
| **Fase** | Fase Hope (H8, 6 h já no roadmap da T-0001). **Depois:** paleta e peças visuais com IA |

## Manna · Transformar em oração

| | |
|---|---|
| **Onde fica o botão** | Depois de recolher a porção do dia, abaixo do texto: "✦ Transformar em oração". Também em cada porção do Vaso |
| **Quem pode** | Todo leitor com o Manna liberado |
| **Entra** | Só o texto da porção do dia (que é o mesmo para todos) |
| **Não entra** | Anotação pessoal do Vaso, nome, histórico |
| **Sai** | `{ oracao (até 500 caracteres), aplicacoes: [2 frases curtas para o dia] }` |
| **Como roda** | **Gerado uma vez por porção, quando o autor publica**, e guardado no `ia_cache`. O autor lê e aprova antes de liberar. Para o leitor, o botão abre a oração na hora, sem custo por pessoa e sem risco de texto não revisado |
| **Cuidados** | Revisão teológica pelo autor; mantém a regra do maná (só a porção de hoje, sem adiantar) |
| **Custo** | ~800 de entrada e ~300 de saída **por porção**, não por leitor (60 porções ≈ 66 mil tokens no total) |
| **Fase** | Fase Pessoal. +4 h |
| **Ferramenta do autor (bônus)** | O mesmo gateway oferece ao autor um "rascunho de porção" a partir de uma referência e de um ciclo temático, para atacar o risco das 60 porções. Só no painel do autor, nunca no app do leitor |

## Atlas · Montar minha trilha

| | |
|---|---|
| **Onde fica o botão** | Atlas → catálogo de jornadas → "✦ Montar minha trilha" (acima da constelação) |
| **Quem pode** | Todo leitor com o Atlas liberado; quantas trilhas depende do plano |
| **Entra** | Tema, livro ou pergunta (até 200 caracteres), tempo por dia (5, 10 ou 20 min), quantos dias (3 a 14). Do banco: índice das etapas já escritas (id, referência, jornada de origem, uma linha de resumo, tipo) |
| **Sai** | `{ titulo, descricao, etapas: [{ etapa_id, dia, por_que (até 120 caracteres) }] }` |
| **Validação** | Todo `etapa_id` existe e o leitor tem direito a ele (etapa paga só com plano pago); dias de 1 a N |
| **Cuidados** | **A IA não escreve conteúdo novo de estudo**: só escolhe e ordena etapas que o autor escreveu e revisou. Assim nenhum "fato" histórico é inventado (ponto da T-0003) e o conteúdo pago continua fora do pacote do app (D-0015) |
| **Custo por chamada** | ~4.000 de entrada (127 etapas hoje) e ~500 de saída |
| **Cota proposta** | Livre 1 trilha/mês · Pago 10/mês |
| **Fase** | Fase Pessoal, depois do P3 (conteúdo em JSON no banco). +6 h |
| **Depois** | Quiz gerado por etapa (o mockup já tem quiz) como segunda receita, também com revisão do autor |

## Kids · Preparar aula

| | |
|---|---|
| **Onde fica o botão** | Kids → Sala (Berçário, Jardim, Exploradores…) → "✦ Preparar aula de domingo" |
| **Quem pode** | `lider_kids`, `professor_kids` |
| **Entra** | Faixa etária da sala, passagem ou tema (referência), duração da aula (20 a 60 min), materiais disponíveis (lista simples) |
| **Não entra** | **Nenhum dado de criança**: nomes, alergias, presença, responsáveis |
| **Sai** | `{ historia (recontada para a idade), atividade (passos e material), pergunta_conversa, versiculo_decorar (referência), oracao_curta, alerta_material (ex.: "evite amendoim se a sala tiver alergia") }` |
| **Cuidados** | O alerta de alergia é genérico e o app o cruza com as alergias da sala **no aparelho do professor, fora da IA**; revisão do líder antes de imprimir ou compartilhar; linguagem adequada à idade |
| **Custo por chamada** | ~600 de entrada e ~1.500 de saída. Cache por (faixa, passagem, duração): a mesma aula serve a outras igrejas sem custo novo |
| **Cota proposta** | 8/mês por igreja |
| **Fase** | Fase Kids, só depois da descoberta com igrejas pagantes. +5 h |

## Zelo · Gerar escala do mês

| | |
|---|---|
| **Onde fica o botão** | Zelo → Escalas → mês → "✦ Gerar escala do mês" |
| **Quem pode** | `dono`, `admin`, líder do ministério |
| **Como funciona** | Duas partes. (1) A IA lê os pedidos que os voluntários escrevem em texto livre ("não posso nos dois primeiros domingos, prefiro servir com a Marta") e transforma em regras estruturadas `{ indisponivel: [datas], prefere_com: [id], maximo_no_mes: n }`. (2) Um **motor de escala determinístico** (o mesmo do Doxa) monta a escala com essas regras, equilibrando quantas vezes cada um serve. LLM é ruim para distribuir vagas com justiça; o motor faz isso sem erro e sem custo |
| **Entra na IA** | Só o texto do pedido e a lista de datas do mês; os voluntários aparecem como ids, nunca por nome |
| **Sai** | Regras por voluntário + a escala proposta, com os conflitos que não deu para resolver |
| **Ações** | Revisar · Trocar pessoas · Publicar (manda o pedido de confirmação) |
| **Custo por chamada** | ~300 de entrada e ~200 de saída por pedido de voluntário; o motor não usa IA |
| **Cota proposta** | Sem limite prático (barato); limite técnico de 300 pedidos/mês por igreja |
| **Fase** | Fase Zelo, depois da descoberta. +6 h (o motor vem do Doxa) |

---

## O que muda nos planos e no app

- Cada plano ganha a cota por função em `plano_modulos.limites` (proposta acima, para o growth-sales-strategist revisar). Nenhum preço aparece no app (D-0005).
- A `/v1/me` passa a dizer, por módulo, quais funções de IA estão liberadas e quantas restam.
- No piloto de março, o app **não mostra nenhum botão de IA** (a T-0003 já pediu: nada de botão desligado à vista). O mockup mostra todos, marcados "depois do piloto".

## Perguntas ao Founder

1. "Rollflow" é o HopeFlow (jornada no WhatsApp)? Se for outro app, qual?
2. Concorda que a IA do Atlas só monte trilhas com etapas já escritas, sem escrever estudo novo?
3. Concorda que a oração do Manna seja gerada uma vez por porção e revisada por você antes de liberar?
4. As cotas por plano propostas fazem sentido como ponto de partida?
