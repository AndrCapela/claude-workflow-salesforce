---
description: Pipeline completo automatizado Salesforce (PO -> Arquiteto -> Dev -> QA) com checkpoints humanos.
---

Execute o pipeline de entrega Salesforce para o seguinte requisito:

$ARGUMENTS

Siga rigorosamente as 4 fases abaixo em sequência:

### FASE 1: PO / Especificador
- Acione o subagente `sf-po` passando o requisito acima.
- **CHECKPOINT 1:** Se o `sf-po` retornar dúvidas ou ambiguidades, apresente-as claramente ao usuário e **PARE a execução** aguardando as respostas.
- Assim que o usuário responder (ou se não houver dúvidas), garanta que `specs/01-historia.md` foi gerado e avance para a Fase 2.

### FASE 2: Arquiteto Salesforce
- Acione o subagente `sf-arquiteto` para ler `specs/01-historia.md` e gerar `specs/02-arquitetura.md`.
- **CHECKPOINT 2:** Apresente o resumo executivo da arquitetura ao usuário e **PARE a execução** perguntando: *"Aprova esta arquitetura para iniciar o desenvolvimento e QA?"*
- Assim que o usuário aprovar, avance para a Fase 3.

### FASE 3: Desenvolvedor Salesforce
- Acione o subagente `sf-dev` para implementar tudo o que foi definido em `specs/02-arquitetura.md`.
- Não pare após o término — avance imediatamente para a Fase 4.

### FASE 4: QA / Code Reviewer (com Auto-Correção)
- Acione o subagente `sf-qa` para auditar o código, rodar análises estáticas/testes e gerar `specs/03-qa-report.md`.
- **Loop de Correção:** Se o veredito em `specs/03-qa-report.md` for **REPROVADO** por apontamentos críticos, acione o `sf-dev` passando o relatório de QA para corrigir os problemas e rode o `sf-qa` novamente (limite máximo de 2 ciclos de correção).
- Ao obter **APROVADO**, apresente o resumo final da entrega, os arquivos modificados e as instruções de deploy/passos manuais.