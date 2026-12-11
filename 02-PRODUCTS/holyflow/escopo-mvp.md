# Escopo mínimo por app · HolyFlow Labs

**Proposta do Product Manager na T-0001 (2026-12-11). Aguarda aprovação do Founder.** As horas são o teto que o produto aguenta; a estimativa técnica é do Tech Lead.

## Base (app HolyFlow + conta única + site com checkout e painel)

**Problema:** um login só e um lugar que mostre o que a pessoa ou a igreja contratou, sem compra passando pela loja.

1. Cadastro, login e troca de senha com o mesmo e-mail e senha no app e no site (D-0002).
2. Criar uma igreja ou entrar por link de convite, com papel (admin, líder, membro). Uma pessoa pode estar em mais de uma igreja.
3. Tela inicial com "Minha igreja" e "Pessoal", listando só os módulos ativos segundo a API. Testado com 3 contas de direitos diferentes.
4. Módulo bloqueado com cadeado e "disponível no plano X" só para admin. Nenhum preço ou link de compra no app (D-0005).
5. Site com planos e checkout Asaas (PIX e cartão) para igreja e para pessoa. Pagamento confirmado libera o módulo em até 5 min, pelo webhook.
6. Painel no site: ver assinatura, trocar de plano, cancelar.
7. Excluir a conta dentro do app; termos e privacidade (lojas e LGPD).

**Fora agora:** login Google/Apple, cupons, boleto, nota fiscal automática, plano anual.
**Métrica:** 95% ou mais dos pagamentos liberam o módulo sem intervenção manual.

## Doxa

**Problema:** o líder monta repertório, culto e escala no WhatsApp e em planilha; o músico chega ao ensaio sem saber tom e ordem.

1. Repertório: música com tom, BPM, letra e cifra; busca por nome.
2. Culto: data e setlist ordenada, com o tom de cada música.
3. Escala: escalar músicos; o músico confirma ou recusa e recebe push.
4. Modo Palco: cifra em tela cheia com transposição, funcionando offline com o culto baixado.
5. Equipe: convite por link e papéis.
6. Plano pessoal (D-0004): repertório próprio e as escalas de todas as igrejas onde toca numa lista só.
7. Painel com o próximo culto e as minhas escalas.

**Fora agora (mesmo com código pronto):** chat, DNA musical e IA de sugestão, compositor, grafo do repertório, afinador, metrônomo, branding próprio da igreja.
**Métrica:** igreja ativa = 2+ cultos montados por mês, 4 semanas seguidas, 70% das escalas respondidas no app.

## Hope + Soul

**Problema:** o visitante vem uma vez, ninguém faz contato e a igreja o perde.

1. Check-in por QR no navegador: nome, WhatsApp e consentimento LGPD, em menos de 60 s, sem instalar nada.
2. Lista de visitantes para a recepção, com status (novo, contatado, voltou).
3. Jornada de 30 dias no WhatsApp com textos editáveis; opt-out "SAIR" respeitado em até 1 mensagem.
4. Cuidado: atribuir visitante a um voluntário e marcar contato feito.
5. Painel: visitantes por semana e % que voltou em 30 dias.
6. Soul mínimo: a IA sugere boas-vindas e tom da jornada a partir de um questionário; nada sai sem o admin aprovar.

**Fora agora:** Radar, identidade visual completa com IA, várias jornadas por igreja, integração com CRMs.
**Métrica:** 90% dos check-ins recebem a mensagem do dia 1 em até 24 h.

## Pessoal (Manna + Atlas)

**Problema:** constância no devocional e no estudo sem excesso de conteúdo.

1. Manna: uma porção por dia, liberada à 0h no fuso do usuário, sem adiantar.
2. Recolher leva ao Vaso: livre mostra 7 dias, pago mostra tudo.
3. Atlas: catálogo de jornadas com progresso na conta; parte livre, parte paga (recorte do Growth).
4. Mesmo progresso no app e na web.
5. Lembrete diário opcional por push.
6. Quem já usa o PWA do Manna entra sem perder o Vaso (se houver usuários).

**Fora agora:** compartilhar, áudio, IA de perguntas, plano de leitura, o mundo do músico entre os domingos, AcademyFlow.
**Métrica:** 25% de retenção no dia 30 no Manna (referência inicial).
**Risco:** 60 porções dão 60 dias; o ritmo de escrita precisa estar definido antes do lançamento.

## Kids · hipótese a validar com igrejas

1. Cadastro da família (responsável e criança: nome, turma, alergias) com consentimento do responsável.
2. Check-in na sala gera código de retirada.
3. Check-out só com o código certo, registrando quem retirou e quando.
4. Lista da sala para o professor.
5. Chamar o responsável por notificação.
6. Dados de criança visíveis só ao papel Kids, com registro de acesso.

**Fora agora:** etiquetas, fotos de crianças, currículo de aulas. **Métrica:** zero retiradas sem código válido.

## Zelo · hipótese a validar com igrejas

1. Voluntário com seus ministérios.
2. Indisponibilidade por data.
3. Escala por ministério, reaproveitando o motor de escala do Doxa.
4. Voluntário confirma ou pede troca.
5. Visão do pastor: quantas vezes cada um serviu no mês, alerta acima de N.

**Fora agora:** finanças e dízimos, patrimônio, células, presença. **Métrica:** 80% das escalas respondidas no app.

## Se o tempo apertar, cortar nesta ordem

1. Painel no site (cancelamento manual por WhatsApp).
2. Atlas sai da fase 2; fica só o Manna.
3. Soul sai do Hope.
4. Plano pessoal do Doxa vai para depois do portão 1 (mexe na D-0004: precisa do Founder).

## Perguntas ao Founder

1. O PWA do Manna tem usuários ativos hoje? Quantos?
2. Quem escreve as porções do Manna depois das 60, e em que ritmo?
3. Quais 5 igrejas entram no Doxa na fase 1?
4. Aprova cortar do Doxa v1 chat, IA (DNA musical, compositor), grafo, afinador e metrônomo?
