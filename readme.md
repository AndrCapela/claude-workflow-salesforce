# 🚀 Claude Code Multi-Agent Pipeline — Salesforce Delivery

Configuração global para o **Claude Code** que estrutura uma esteira multiagente especializada em **Salesforce**, utilizando subagentes isolados (`agents/`), habilidades sob demanda (`skills/`) e comandos orquestrados (`commands/`) sem interferir em repositórios de outras stacks (Python, Node, etc.).

## 📂 Estrutura do Repositório

Este repositório é mapeado diretamente para o diretório global `~/.claude/` do usuário, utilizando um `.gitignore` em modo *allowlist* para versionar **apenas** skills, subagentes e comandos. Credenciais, históricos de sessão (`projects/`), caches locais e o arquivo pessoal `CLAUDE.md` ficam intencionalmente fora do Git para não sobrescrever preferências locais de cada desenvolvedor.

```text
~/.claude/
├── .gitignore                                  # Protege dados locais e CLAUDE.md pessoal (allowlist)
├── README.md                                   # Esta documentação
├── skills/
│   └── salesforce-standards/
│       ├── SKILL.md                            # Skill ativada em contexto Salesforce
│       └── boas-praticas.md                    # Guia de padrões, nomenclatura e segurança
├── agents/
│   ├── sf-po.md                                # Subagente 1: PO / Especificador (Sonnet)
│   ├── sf-arquiteto.md                         # Subagente 2: Arquiteto Salesforce 80/20 (Opus)
│   ├── sf-dev.md                               # Subagente 3: Desenvolvedor Salesforce (Sonnet)
│   ├── sf-qa.md                                # Subagente 4: QA / Code Reviewer (Opus)
│   └── sf-docs.md                              # Subagente 5: Documentação Viva as-built (Sonnet)
└── commands/
    └── sf-pipeline.md                          # Comando /sf-pipeline (Orquestrador Mestre)
```

## ⚙️ Instalação em uma Nova Máquina

Siga os passos abaixo para replicar essa configuração em qualquer computador com o **Claude Code** instalado.

### 1. Instale sem sobrescrever sua sessão ou seu `CLAUDE.md`

Caso você já utilize o Claude Code na máquina, a pasta `~/.claude` já existirá com suas credenciais, históricos e seu `CLAUDE.md` pessoal. **Não a apague.** Clone o repositório em um diretório temporário e restaure apenas os arquivos rastreados:

#### Linux / macOS:
```bash
git clone https://github.com/AndrCapela/claude-workflow-salesforce.git /tmp/claude-config
mkdir -p ~/.claude
cp -r /tmp/claude-config/.git ~/.claude/
cp /tmp/claude-config/.gitignore ~/.claude/
cd ~/.claude
git checkout -- .
rm -rf /tmp/claude-config
```

#### Windows (PowerShell):
```powershell
git clone https://github.com/AndrCapela/claude-workflow-salesforce.git "$env:TEMP\claude-config"
New-Item -ItemType Directory -Force -Path "$HOME\.claude" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\claude-config\.git" "$HOME\.claude\"
Copy-Item -Force "$env:TEMP\claude-config\.gitignore" "$HOME\.claude\"
Set-Location "$HOME\.claude"
git checkout -- .
Remove-Item -Recurse -Force "$env:TEMP\claude-config"
```

### 2. Valide o isolamento do Git

Execute `git status` dentro de `~/.claude/`. O Git deve mostrar a árvore limpa (*working tree clean*), ignorando automaticamente credenciais, histórico de sessões e seu `CLAUDE.md` local.

---

## 📁 Estrutura Esperada nos Projetos Salesforce (SFDX)

O pipeline segue a estrutura padrão do Salesforce DX (`force-app/main/default/`), mantendo a documentação viva em `docs/` (versionada no Git) e os artefatos temporários da demanda em `specs/` (fora de `packageDirectories`, sem impactar deploys via `sf` CLI):

```text
<projeto-salesforce>/
├── sfdx-project.json
├── force-app/main/default/           # Metadados SFDX (classes, triggers, flows, lwc, objects...)
├── specs/                            # Artefatos temporários da demanda (recomendado no .gitignore)
│   ├── 01-historia.md
│   ├── 02-arquitetura.md
│   └── 03-qa-report.md
└── docs/                             # Documentação viva mantida automaticamente pelo sf-docs
    ├── README.md                     # Índice geral do projeto
    ├── objects/                      # 1 arquivo por objeto impactado (ex: Case.md)
    ├── processes/                    # 1 arquivo por processo ponta a ponta (ex: case-management.md)
    ├── classes/                      # 1 arquivo por classe Apex de produção relevante
    ├── integrations/                 # Sob demanda (callouts, Named Credentials, Platform Events)
    └── lwc/                          # Sob demanda (LWCs reutilizáveis ou complexos)
```

> **Respeito a repositórios existentes:** Caso o projeto já possua uma pasta `docs/` com outra estrutura, todos os agentes respeitam automaticamente a organização e o idioma já adotados no repositório.

---

## 🛠️ Como Usar nos Projetos Salesforce

Não é necessário copiar nenhum arquivo de configuração para dentro dos seus repositórios SFDX. Os subagentes, skills e comandos ficam disponíveis globalmente em qualquer projeto.

### Modo 1: Pipeline Completo Automatizado (Recomendado)

Dentro da raiz de um repositório Salesforce no terminal, inicie o `claude` e execute o comando mestre passando o requisito de negócio:

```text
/sf-pipeline Preciso validar o limite de crédito da Conta antes de mover uma Oportunidade para Closed Won, bloqueando o fechamento se o valor ultrapassar o saldo disponível.
```

#### O que acontece em cada fase:

1. **`FASE 1 — Subagente sf-po`:** Lê a documentação existente em `docs/` e inspeciona `force-app/` antes de analisar o pedido. **Pausa** para fazer perguntas caso existam ambiguidades. Assim que você responde, gera `specs/01-historia.md`.
2. **`FASE 2 — Subagente sf-arquiteto`:** Lê `specs/01-historia.md`, `docs/` e `force-app/`, aplica a **Regra 80/20** (priorizando Flows, Dynamic Forms e Custom Metadata antes de Apex/LWC) e gera `specs/02-arquitetura.md` incluindo o plano de impacto em `docs/`. **Pausa** aguardando seu *"Aprovado"*.
3. **`FASE 3 — Subagente sf-dev`:** Implementa todos os metadados XML, Flows, classes Apex (`bulkified`, sharing explícito, `WITH USER_MODE`), LWCs e classes de teste (`*Test.cls` com `Assert` e cenários bulk 200+) em `force-app/main/default/`.
4. **`FASE 4 — Subagente sf-qa`:** Em uma janela de contexto limpa, revisa o `git diff` contra `boas-praticas.md` e `docs/` (para evitar regressões), executa o Salesforce Code Analyzer (`sf code-analyzer run` / `sf scanner run`) via Bash e gera `specs/03-qa-report.md`. Se encontrar falhas críticas, **aciona o `sf-dev` automaticamente** para corrigir (até 2 ciclos).
5. **`FASE 5 — Subagente sf-docs`:** Após aprovação do QA, cruza o plano com o código final aprovado (*as-built*) e atualiza os arquivos existentes em `docs/` (ou cria novos seguindo o padrão SFDX), entregando também o checklist de passos manuais de pré/pós-deploy.

### Modo 2: Invocação Individual de Subagentes

Você pode acionar qualquer subagente isoladamente mencionando-o no prompt do Claude Code:

| Exemplo de Prompt | Quando usar |
| :--- | :--- |
| `Use o agente sf-po para refinar: <requisito>` | Apenas para levantar dúvidas e gerar User Stories + Gherkin. |
| `Use o agente sf-arquiteto para planejar a specs/01-historia.md` | Para desenhar a arquitetura técnica a partir de uma história pronta. |
| `Use o agente sf-dev para implementar a specs/02-arquitetura.md` | Para gerar código e testes a partir de uma arquitetura definida. |
| `Use o agente sf-qa para auditar minhas alterações atuais` | Para revisar códigos ou PRs escritos manualmente. |
| `Use o agente sf-docs para atualizar docs/ com base no git diff atual` | Para gerar ou atualizar a documentação viva após alterações manuais. |

---

## 🔄 Atualizando as Regras no GitHub

Sempre que evoluir um subagente, comando ou regra em `boas-praticas.md`:

```bash
cd ~/.claude
git status
git add .
git commit -m "chore: atualiza subagentes e diretrizes Salesforce"
git push
```

> **Nota sobre Precedência:** Se um projeto/cliente específico possuir regras próprias definidas em um `CLAUDE.md` local ou `.claude/rules/` na raiz do repositório, o Claude Code dará prioridade automática às regras do cliente sobre as diretrizes globais.