---
name: preparar-release
description: Prepara uma publicação no Founder OS - confere aprovações e relatórios, monta o checklist de release com o DevOps & Release Engineer e pede a confirmação final do Founder.
---

# /preparar-release

1. Confira na tarefa: relatório do Tech Lead aprovado, relatório do QA aprovado, relatório do Security & Privacy quando a tarefa tocar login, dados pessoais, pagamento ou segredos, e **aprovação final do Founder** registrada.
2. Se faltar qualquer item, pare e diga qual.
3. Acione o `devops-release-engineer` para montar o checklist em `04-TEMPLATES/release.md`: o que vai, migrações, variáveis novas (só nomes), plano de volta atrás e verificação pós-publicação.
4. Mostre o checklist ao Founder e pergunte: "Posso publicar <o quê> em <onde>?".
5. Só publique com "pode publicar". Depois, registre em `02-PRODUCTS/<produto>/releases.md` com a evidência real.
