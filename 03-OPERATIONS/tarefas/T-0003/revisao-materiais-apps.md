# T-0003 · Revisão dos materiais dos apps

Feita pelo Chief of Staff no turno de 12/12/2026, nos papéis de product-strategist (mercado), product-manager (escopo) e product-designer (design). Não muda o plano de março: o que vale para depois do piloto está marcado **depois**; o que pede decisão do Founder está marcado **decisão**.

## O que foi lido

| Material | Onde |
|---|---|
| Ficha, escopo, arquitetura, arquitetura-alvo, segurança e roadmap | `02-PRODUCTS/holyflow/` |
| Plano de março | `03-OPERATIONS/tarefas/T-0002-lancamento-em-marco.md` |
| Landing do Atlas (`atlasflow-landing.html`, 40 KB) e app do Atlas (`atlasflow-app.html`, 248 KB) | Enviados pelo Founder em 12/12, lidos como dados na pasta do projeto, fora dos repositórios |
| Apps de louvor nas lojas | Busca na App Store do Brasil em 12/12 (só nomes) |

Não tive acesso ao `louveflow-pro` (telas do Doxa, API), ao PWA do Manna nem a nenhuma tela do Hope. O que depende deles está marcado **Não verificado**.

## Os três pontos que pesam mais

1. **A landing do Atlas promete o que a v1 não tem.** Doxa e Hope aparecem como "Disponível", com "a IA que monta a setlist pelo tema da pregação" e o "Radar de IA". A v1 de março corta a IA do build, o Hope é da fase 3 e o Radar saiu do escopo. Se a página estiver no ar, quem chegar por ela espera algo que não existe. **Não verificado:** se ela está publicada. **Decisão.**
2. **A lista de espera não guarda ninguém.** O formulário responde "Anotado. Você vai saber antes de todo mundo.", mas o envio só escreve no console do navegador; o código tem um `TODO` para o endpoint. Cada inscrição feita nela hoje se perde. Mesma ressalva: **Não verificado** se a página está no ar. **Decisão.**
3. **A tradução bíblica do Atlas não está identificada.** O app traz 94 versículos com texto ("No princípio criou Deus os céus e a terra."), em redação de família Almeida, sem dizer qual edição. Algumas edições têm direitos de editora. Antes de cobrar pelo Atlas, é preciso saber qual é e se a licença permite. **Depois** (fase Pessoal), mas a resposta é barata.

## Por app

### Doxa (v1 do piloto)

- **Mercado.** A App Store do Brasil já mostra apps de equipe de louvor com escala e repertório: LouveApp, Cante: Equipes de Louvor, WorshipNotes, Levites e Servus (busca de 12/12; preços e recursos **Não verificado**). O diferencial que a landing vende, a IA de setlist, não entra na v1. Sobram como diferencial de março: uma conta para a igreja toda e a escala com confirmação e push. Sugestão: o strategist compara os 5 em recurso e preço antes de você fixar o valor da cobrança manual do piloto.
- **Escopo.** O Modo Palco offline foi para a v1.1, mas o domingo é justamente o dia de sinal ruim. Para o piloto, a tela precisa dizer com clareza "sem internet" e manter o culto já aberto. Isso é estado de tela, não recurso novo, e cabe nas telas do Doxa da semana 10. Indisponibilidade de músico ficou fora da v1; vale perguntar às 5 igrejas se elas escalam sem isso.
- **Design.** As 33 telas mudam de lugar (`igreja/[id]/doxa`) e as cortadas somem. Ponto de atenção: nenhuma tela pode sobrar com botão de IA desligado ou de compra (D-0005).
- **Faltou ver:** as 33 telas.

### Hope + Soul (fase 3, fora de março)

- **Mercado.** A jornada de 30 dias depende de WhatsApp pela Evolution API. **Não verificado:** se ela roda pela API oficial do WhatsApp ou por conexão não oficial. Na não oficial, o número da igreja pode ser bloqueado, o que derruba o produto inteiro. **Depois**, mas é a primeira pergunta da fase 3.
- **Escopo.** Os achados N1, N4 e N5 (visitantes visíveis sem login, igreja de alguém descoberta sem login, check-in sem consentimento) mostram que o Hope precisa nascer com o consentimento no próprio check-in. Já está no escopo; fica como critério de aceite obrigatório.
- **Design.** Check-in em menos de 60 s no navegador: o texto do consentimento precisa caber sem rolar no celular.
- **Faltou ver:** o app Hope v2 (fora do GitHub, talvez no notebook devolvido) e qualquer tela do Soul.

### Manna (fase Pessoal)

- **Mercado.** Retenção no dia 30 de 25% é a meta. O risco já anotado continua o maior: 60 porções dão 60 dias e o ritmo de escrita não está definido.
- **Escopo.** "Quem já usa o PWA entra sem perder o Vaso" depende de saber se há usuários (pergunta aberta desde a T-0001).
- **Faltou ver:** o próprio PWA. Não abri o endereço de produção nesta revisão.

### Atlas (fase Pessoal)

- **O que tem.** 28 jornadas com 127 etapas, 7 crônicas e 94 versículos, tudo dentro do HTML. A ficha fala em "70+ jornadas escritas": **Não verificado** onde estão as outras.
- **Design, pontos fortes.** Narração pela voz do aparelho, opção "Menos movimento", respeito a `prefers-reduced-motion`, 44 atributos de acessibilidade, entrada como visitante com dados só no aparelho. É o material mais acabado do ecossistema.
- **Design, pontos a melhorar.** Tudo num arquivo de 248 KB com o conteúdo inteiro dentro: o conteúdo pago estaria no pacote. A D-0015 e o bloco P3 já resolvem isso (conteúdo como dado); só confirma a prioridade.
- **Escopo.** O app tem "Trilhas Kids" (crianças) dentro do Atlas, e existe o KidsFlow como mundo separado. Vale decidir o nome para não confundir as igrejas. Se as trilhas infantis ganharem conta, entram as regras de dado de menor. **Depois.**
- **Conteúdo.** Cada etapa traz um "fato" histórico ou de língua original (por exemplo, sobre o verbo *bará* e o rolo de Isaías de Qumran). O leitor vai tomar isso como autoridade: uma revisão teológica antes de vender evita correção pública depois. **Depois.**
- **Mercado.** A landing fala com "o estudo, o púlpito e a célula", ou seja, com pessoa e com igreja ao mesmo tempo. O plano trata o Atlas como pessoal e pago. Falta decidir para quem é a primeira venda; isso também pesa na regra da Apple para módulos pessoais pagos, já anotada como risco.

### Kids e Zelo (só conceito)

- Não há material além das hipóteses do escopo. Sugestão sem custo de horas: durante o piloto, fazer as mesmas 3 perguntas às 5 igrejas (como fazem hoje o check-in infantil e a escala de voluntários, e quanto pagariam). Isso valida os dois antes de qualquer linha de código.
- O Zelo reaproveita o motor de escala do Doxa: o piloto já vai mostrar se esse motor serve para outros ministérios.

## O que mais ajudaria (prints e materiais)

| App | O que mandar |
|---|---|
| Doxa | Prints das telas principais: lista de músicas, culto com setlist, escala do lado do líder e do músico, Modo Palco |
| Hope | Qualquer print ou vídeo do Hope v2 e do check-in por QR |
| Soul | O questionário e um exemplo de resultado |
| Manna | Prints do "hoje", do Vaso e da entrada, e quantas pessoas usam |
| Atlas | Onde estão as outras jornadas, se existirem, e qual tradução bíblica foi usada |
| Landing do Atlas | Se está publicada e em que endereço |
| Kids e Zelo | Nada por enquanto: o próximo passo é a conversa com as igrejas |

## Decisões que ficam com o Founder

1. Landing do Atlas: o Founder informou em 12/12 que ela **não está publicada**. A correção (tirar o "Disponível" de Doxa e Hope e só mostrar a lista de espera quando ela gravar de verdade) fica anotada como condição para publicar, sem trabalho agora.
2. Mandar os prints da tabela acima para a revisão de design ir além do Atlas.
