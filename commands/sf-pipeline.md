---
description: Pipeline completo automatizado Salesforce (PO -> Arquiteto -> Dev -> QA -> Docs) com checkpoints humanos.
---

Execute o pipeline de entrega Salesforce para o seguinte requisito:

$ARGUMENTS

Siga rigorosamente as 5 fases abaixo em sequência:

### FASE 1: PO / Especificador
- Acione o subagente `sf-po` passando o requisito acima (ele deve consultar `docs/` e `force-app/` antes de responder).
- **CHECKPOINT 1:** Se o `sf-po` retornar dúvidas ou ambiguidades, apresente-as claramente ao usuário e **PARE a execução** aguardando as respostas.
- Assim que o usuário responder (ou se não houver dúvidas), garanta que `specs/01-historia.md` foi gerado e avance para a Fase 2.

### FASE 2: Arquiteto Salesforce
- Acione o subagente `sf-arquiteto` para ler `specs/01-historia.md`, a documentação existente em `docs/` e os metadados em `force-app/`, gerando `specs/02-arquitetura.md`.
- **CHECKPOINT 2:** Apresente o resumo executivo da arquitetura (incluindo o plano de impacto em `docs/`) ao usuário e **PARE a execução** perguntando: *"Aprova esta arquitetura para iniciar o desenvolvimento, QA e documentação?"*
- Assim que o usuário aprovar, avance para a Fase 3.

### FASE 3: Desenvolvedor Salesforce
- Acione o subagente `sf-dev` para implementar tudo o que foi definido em `specs/02-arquitetura.md`, respeitando os contratos e padrões já documentados em `docs/` (se houver).
- Não pare após o término — avance imediatamente para a Fase 4.

### FASE 4: QA / Code Reviewer (com Auto-Correção)
- Acione o subagente `sf-qa` para auditar o código, rodar análises estáticas/testes e gerar `specs/03-qa-report.md`.
- **Loop de Correção:** Se o veredito em `specs/03-qa-report.md` for **REPROVADO** por apontamentos críticos, acione o `sf-dev` passando o relatório de QA para corrigir os problemas e rode o `sf-qa` novamente (limite máximo de 2 ciclos de correção).
- Se continuar **REPROVADO** após os 2 ciclos, **PARE a execução** e apresente os bloqueios ao usuário sem avançar para a Fase 5.
- Ao obter **APROVADO**, avance imediatamente para a Fase 5.

### FASE 5: Documentação Viva (`docs/`)
- Acione o subagente `sf-docs` para atualizar a documentação existente em `docs/` (ou criar novos arquivos seguindo a estrutura padrão SFDX) com base no código final aprovado (*as-built*).
- Ao concluir, apresente o resumo final da entrega:
  1. Arquivos criados/modificados em `force-app/`.
  2. Resultado das validações de QA (e o que não pôde ser executado).
  3. Arquivos criados/atualizados em `docs/`.
  4. Instruções de deploy e passos manuais (pré/pós-deploy).