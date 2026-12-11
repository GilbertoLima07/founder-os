---
name: registrar-decisao
description: Registra uma decisão (técnica ou de negócio) no Founder OS no modelo ADR, com status, alternativas e consequências.
---

# /registrar-decisao

1. Veja o maior número em `03-OPERATIONS/decisoes/` e use o seguinte (`D-0001`…).
2. Crie `03-OPERATIONS/decisoes/D-XXXX-titulo-curto.md` a partir de `04-TEMPLATES/adr.md`.
3. Status:
   - **Proposta** quando veio de um especialista;
   - **Aceita** só com a aprovação do Founder, registrando a data e as palavras dele;
   - **Substituída** quando outra decisão a troca (aponte qual).
4. Adicione a linha em `03-OPERATIONS/decisoes/README.md`.
5. Se a decisão muda a arquitetura ou as regras de um produto, atualize `02-PRODUCTS/<produto>/arquitetura.md`.
