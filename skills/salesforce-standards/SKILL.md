---
name: salesforce-standards
description: Padrões de arquitetura, desenvolvimento e governança Salesforce GFT. Ativar ao trabalhar em projetos SFDX, Apex, LWC, Flows ou metadados Salesforce.
---

# Padrões Salesforce (Arquitetura e Código)

Antes de desenhar arquiteturas, escrever código Apex/LWC ou fazer Code Review, **leia obrigatoriamente** o arquivo complementar `~/.claude/skills/salesforce-standards/boas-praticas.md` e siga rigorosamente todas as diretrizes e convenções de nomenclatura descritas nele.

## Resumo dos Pilares Obrigatórios
1. **Regra 80/20 (Declarativo Primeiro):** Priorize sempre recursos padrão e declarativos (Flows, Validation Rules, Formula Fields, objetos padrão) antes de propor Apex ou LWC. Justifique tecnicamente qualquer uso de código customizado.
2. **Precedência do Cliente:** Caso o repositório possua regras específicas do cliente (ex: em `.claude/rules/` ou `CLAUDE.md` local), elas têm prioridade sobre o padrão global.
3. **Governor Limits & Bulkification:** Todo código Apex deve ser 100% bulkified. Nunca execute SOQL ou DML dentro de loops.
4. **Segurança:** Declare explicitamente `with sharing`, `inherited sharing` ou `without sharing` em toda classe Apex, e aplique CRUD/FLS (`WITH USER_MODE`, `as user` ou `Security.stripInaccessible()`).
5. **Testes:** Classes `@isTest` devem cobrir cenários positivos, negativos e em massa (200+ registros), usando `Assert` (nunca `System.assert`) e classes `*Factory` anotadas com `@isTest`.