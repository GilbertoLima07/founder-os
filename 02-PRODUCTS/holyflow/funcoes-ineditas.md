# HolyFlow · funções inéditas por app (visão de produto)

| Campo | Valor |
|---|---|
| Tarefa | T-0005 (segunda parte) |
| Pedido | Founder, 13/12/2026: análise de mercado dos apps que já existem e funções inéditas por app, "como algo que eu compraria antes mesmo de lançar" |
| Squad | product-strategist (mercado), product-designer (o que dá para demonstrar), growth-sales-strategist (o que vende) |
| Natureza | Conceitual. Não muda o plano de março, as horas da T-0002 nem o escopo do piloto (só Doxa em 08/03/2027) |
| Status | Proposta para revisão do Founder |

## Como ler

- **Inédita** quer dizer: não encontramos nos apps que lemos (lista em Fontes). Não é uma garantia de que nenhum app no mundo faz algo parecido.
- **Diferencial de venda:** Alto (vira argumento na demonstração e no anúncio), Médio (ajuda a fechar), Baixo (o cliente espera ter).
- **Esforço aproximado,** em horas do Founder com o time de agentes, sem contar QA e loja: P até 8 h · M de 8 a 20 h · G acima de 20 h. Com 10 a 12 h por semana, uma função M ocupa uma a duas semanas.
- **Demonstração:** Sim quando dá para mostrar no mockup (tela navegável com dados de exemplo) antes de construir. É a forma barata de "encher os olhos" sem apertar a margem do lançamento.
- As funções de IA da primeira parte (ia-por-app.md) continuam valendo e não se repetem aqui.

## O que o mercado já entrega (mesa posta)

Isto o cliente já espera. Ter é obrigação, não argumento de venda.

| Perfil | O que os concorrentes já fazem | Onde vimos |
|---|---|---|
| Louvor e escala | Ordem do culto, biblioteca com tons e arranjos, transpor, player com partes isoladas, escala com bloqueio de datas e auto-escala, chat da equipe | Planning Center Services; MultiTracks Playback (click, guia, setlists, troca de tom e andamento); Cifra Club (ajuste de tom, listas de repertório, rolagem que acompanha) |
| Acolhimento de visitantes | Cartão digital por QR, mensagem de agradecimento no mesmo dia, sequência de 6 semanas, lembrete antes do domingo, "sentimos sua falta" após 3 semanas, agendar visita | Text In Church |
| Devocional | Conteúdo diário, diário pessoal, ofensiva (streak) e reparo de ofensiva, grupos, áudio guiado com narrador e timer de sono, desafios coletivos, planos com amigos, imagens de versículo | Glorify, Hallow, YouVersion |
| Discipulado e trilhas | Vídeos com guia de estudo, grupos com líder, tarefas com acompanhamento de quem começou e terminou, assistir junto, perguntas interativas; células com relatórios ao discipulador | RightNow Media, CelulApp |
| Ministério infantil | Check-in por QR, etiqueta de retirada, contato do responsável, presença automática, alertas de emergência, lotação das salas ao vivo; histórias animadas com recompensas | Tithe.ly (lista de 10 recursos), Bible App for Kids |
| Voluntários e dons | Escala, trocas, preferências por família; teste SHAPE com etiquetas manuais no cadastro para achar quem tem cada dom | Planning Center Services, ChurchTrac |
| Gestão no Brasil | Membros, financeiro, células, check-in infantil, app com a marca da igreja, de R$ 35 a R$ 150 por mês | Igrejanize, SIGE, inChurch, Eklesia (via comparativo Hackceleration) |
| IA para igrejas | Sermão vira resumo, cortes de vídeo, posts, guia de pequeno grupo e newsletter | Pulpit AI (Subsplash) |

**Leitura de mercado:** cada concorrente resolve um pedaço (louvor, visitante, devocional, kids) e quase nenhum liga um pedaço ao outro. O Pulpit AI liga o sermão ao conteúdo, mas para no marketing. O espaço livre é **a semana da igreja inteira girando em torno do mesmo tema, e cada ministério alimentando o próximo**. É aí que o HolyFlow tem o que ninguém tem, porque já nasce como um app com módulos e um só cadastro.

## A função âncora do ecossistema

### Domingo Conectado (todos os mundos)

O pastor define a série e o tema do domingo uma vez. A partir disso:

- **Doxa** sugere a setlist pelo tema (função de IA já proposta) e mostra o tema no culto.
- **Manna** entrega as porções da semana ligadas à mensagem de domingo.
- **Atlas** abre para as células a etapa ou as perguntas da semana sobre o mesmo texto.
- **Kids** recebe a aula com o mesmo texto, adaptada à idade.
- **Hope** cita a série na mensagem da jornada que cai naquela semana.
- **Zelo** mostra à equipe de serviço o tema e o que é especial no culto.

| Diferencial | Esforço | Demonstração | Fase |
|---|---|---|---|
| Alto. É a frase de venda: "uma igreja, um tema, a semana toda". Nenhum app lido faz isso entre ministérios | G (tabela de séries e temas, um campo `tema_id` nos itens de cada módulo, telas de leitura) | Sim, e é a primeira a entrar no mockup | Depois do piloto. Precisa de pelo menos Doxa + Manna para fazer sentido |

Cuidados: versículo só por referência até a tradução estar licenciada; o pastor aprova o que cada módulo publica.

## Funções por app

### Doxa (louvor)

| Função | O que faz | Por que é inédita | Diferencial | Esforço | Demonstração |
|---|---|---|---|---|---|
| **Prontidão do ensaio** | Cada músico marca "estou pronto" em cada música da escala depois de estudar a sua parte. O líder vê, até sábado, quem está pronto, quem não abriu e quais músicas estão em risco | O Planning Center confirma presença na escala e tem o player, mas não mostra se cada um estudou cada música | Alto. Dor real de todo líder de louvor | P | Sim |
| **Tom por voz** | Guarda a extensão confortável de cada cantor (do grave ao agudo, informada por ele) e sugere o tom de cada música para quem vai ministrar | Os apps transpõem e guardam tons por arranjo, não pela voz de quem canta | Alto para ministros e diretores musicais | M (cálculo determinístico, sem IA) | Sim |
| **Saúde do repertório** | Mostra músicas repetidas demais, músicas esquecidas há meses e o equilíbrio de andamento e de tema nos últimos cultos | Planning Center mostra as músicas mais usadas entre igrejas, não o desgaste do repertório da própria igreja | Médio | P | Sim |
| **Ponte entre músicas** | Sugere a ordem e a passagem entre músicas pelo tom e pelo andamento (por exemplo, "suba meio tom" ou "use um pad em Ré") | O Playback faz transições de áudio prontas; não sugere a passagem para a banda ao vivo | Médio | P | Sim |

### Hope (acolhimento) e Soul (identidade)

| Função | O que faz | Por que é inédita | Diferencial | Esforço | Demonstração |
|---|---|---|---|---|---|
| **Padrinho do visitante** | Sugere à recepção um membro com perfil parecido para acompanhar o visitante (faixa etária, bairro, fase de vida), só com os campos que o visitante autorizou | Text In Church lembra a equipe de ligar, mas não escolhe quem combina com quem | Alto. "Ninguém fica sozinho" vende para pastor | M | Sim |
| **Termômetro de acolhimento** | Funil do mês: visitou, recebeu mensagem, voltou, entrou numa célula, começou a servir. Compara com os meses anteriores | Os concorrentes automatizam mensagens; não lemos nenhum que mostre o caminho do visitante até servir | Alto para o pastor que decide a compra | M (depende de Atlas e Zelo para as últimas etapas) | Sim |
| **Mapa de dons da igreja** (Soul) | Visão do pastor, sem nomes, de quais dons sobram e quais faltam na igreja, cruzada com as vagas abertas no Zelo. O membro recebe "o ministério X precisa de alguém com o seu perfil" | No ChurchTrac o SHAPE vira etiqueta manual; não há ligação automática com as vagas da escala | Alto | M | Sim |

Cuidados: Padrinho e Mapa de dons usam só dados que a pessoa autorizou; o visitante pode sair com SAIR; o pastor vê totais, não respostas individuais do Soul.

### Manna (devocional)

| Função | O que faz | Por que é inédita | Diferencial | Esforço | Demonstração |
|---|---|---|---|---|---|
| **Manna da igreja** | A igreja escolhe que a porção da semana acompanhe a série de domingo (parte do Domingo Conectado). O membro sente que o devocional continua a mensagem | YouVersion e Glorify têm planos gerais; o Pulpit AI gera conteúdo do sermão, mas não um devocional diário que abre no horário | Alto | M (sem o Domingo Conectado inteiro) | Sim |
| **Voz da casa** | A porção pode ter áudio gravado por alguém da própria igreja (pastor, líder), não por um narrador desconhecido | Hallow deixa escolher o narrador do app; não lemos um app em que a voz é a da igreja | Alto. Emociona na demonstração | M (gravação, armazenamento, moderação) | Sim |
| **Retrospectiva do Vaso** | Um resumo do mês e do ano: dias recolhidos, temas que mais marcaram, versículo do ano, em uma imagem para compartilhar. As respostas escritas nunca aparecem | Os apps contam ofensiva; não lemos uma retrospectiva no estilo "seu ano" | Alto. Gera divulgação espontânea | P | Sim |

### Atlas (trilhas e discipulado)

| Função | O que faz | Por que é inédita | Diferencial | Esforço | Demonstração |
|---|---|---|---|---|---|
| **Constelação da célula** | A célula faz uma jornada junta. Cada estrela acende quando todos concluem a etapa, e o líder vê quem precisa de ajuda | RightNow acompanha tarefas por pessoa; não lemos um progresso coletivo visual | Alto, combina com a Galáxia que já existe | M | Sim |
| **Marcos com a igreja** | Ao concluir uma trilha (por exemplo, a de batismo), o líder confirma e a pessoa recebe um marco que a igreja reconhece no culto | Os apps dão medalhas automáticas; aqui o marco é confirmado por uma pessoa da igreja | Médio | P | Sim |

### Kids (ministério infantil)

| Função | O que faz | Por que é inédita | Diferencial | Esforço | Demonstração |
|---|---|---|---|---|---|
| **Ponte casa-igreja** | No check-out, o responsável recebe um cartão: o que a criança aprendeu hoje, um versículo por referência e uma pergunta para o jantar | Os apps de check-in infantil cuidam da segurança; o conteúdo infantil fica em outros apps. Ninguém liga a aula de domingo à conversa em casa | Alto. Pais e pastores compram isso | P | Sim |
| **Figurinhas da história** | A criança junta uma figurinha por história vivida na sala; o álbum fica no celular do responsável | Bible App for Kids dá recompensas no app; aqui a figurinha vem da presença na igreja | Médio | M | Sim |

Cuidados: nenhuma foto de criança; nada vai para a IA com dado de criança; o álbum fica na conta do responsável; a figurinha mostra só a história, não a criança.

### Zelo (voluntários)

| Função | O que faz | Por que é inédita | Diferencial | Esforço | Demonstração |
|---|---|---|---|---|---|
| **Gratidão do pastor** | Todo mês o voluntário recebe um cartão com quantas vezes serviu e uma frase do pastor, que o pastor só assina | Os apps lembram da escala; não lemos um reconhecimento mensal automático | Médio. Ajuda a reter voluntário | P | Sim |
| **Caminho do servo** | O voluntário vê o próximo passo no ministério (auxiliar, titular, líder), com a trilha do Atlas que prepara para ele | Escala e formação estão em apps separados no mercado | Médio | M | Sim |

O alerta de "servindo demais" e as trocas já estão no mockup e no plano; não entram aqui como novidade.

## Vitrine recomendada

Para encher os olhos sem apertar a margem: mostrar no mockup antes de construir, com a faixa "em breve", estas cinco.

1. **Domingo Conectado:** a frase de venda do ecossistema.
2. **Prontidão do ensaio (Doxa):** é o único módulo do piloto, e a função é pequena.
3. **Ponte casa-igreja (Kids):** emociona pais e pastores, esforço pequeno.
4. **Retrospectiva do Vaso (Manna):** gera divulgação espontânea.
5. **Mapa de dons da igreja (Soul + Zelo):** mostra que os módulos conversam.

Só a Prontidão do ensaio cabe perto do piloto, e mesmo ela fica para depois de 08/03/2027, salvo decisão do Founder. As outras ficam como roteiro para a v1.1 em diante.

## Perguntas para o Founder

1. A vitrine acima é a que você mostraria para um pastor? Trocaria alguma?
2. Posso colocar essas cinco no mockup, no mesmo link privado, marcadas como "em breve"?
3. A Prontidão do ensaio entra na lista da v1.1 do Doxa ou fica só como demonstração por enquanto?

## Fontes (lidas em 13/12/2026)

- Planning Center Services: https://planningcenter.com/services
- MultiTracks Playback (App Store): https://apps.apple.com/app/id751755884
- Cifra Club (App Store Brasil): https://apps.apple.com/BR/app/id921625944
- Text In Church, acompanhamento de visitantes: https://textinchurch.com/use-case/follow-up-with-guests
- Glorify (faith.tools): https://faith.tools/app/48-glorify
- Hallow, visão geral do app: https://help.hallow.com/en/articles/9650908-overview-of-the-mobile-app
- YouVersion Bible App (App Store): https://apps.apple.com/us/app/bible/id282935706
- RightNow Media, recursos do app: https://www.rightnowmedia.org/app-store
- CelulApp (App Store Brasil): https://apps.apple.com/br/app/celulapp/id6754396119
- Tithe.ly, recursos de check-in infantil: https://get.tithe.ly/blog/10-must-have-features-in-kids-check-in-software-for-safer-sunday-services
- Bible App for Kids (App Store): https://apps.apple.com/US/app/id668692393
- ChurchTrac, teste SHAPE: https://www.churchtrac.com/blog/what-is-the-shape-test
- Inchurch PRO (App Store): https://apps.apple.com/mx/app/id6752422929
- Comparativo de sistemas de gestão de igreja (Hackceleration): https://hackceleration.com/pt/labs/melhor/sistema-de-gestao-de-igreja
- Pulpit AI (Subsplash): https://www.subsplash.com/blog/pulpit-ai-how-it-works

Preços e recursos mudam; o que está acima reflete as páginas no dia da leitura. Algumas páginas vieram de cópia guardada pela ferramenta de leitura (até 6 semanas antes).
