# Próxima Sessão: 2026-01-21 20:00 - Implementação DEL-9 Monorepo DDD

**Objetivo:** Implementar INFRA-001 (Monorepo Structure DDD) - primeira issue Onda 1, foundation de tudo mais

**Por Que Esta Issue Primeiro:**

- Complexidade LOW (<1h) - ideal warm-up início sessão
- Zero dependencies - pode começar imediatamente sem esperar outras issues
- **Bloqueia todas outras issues** - Docker, Firebase, Gemini, Schemas todos precisam estrutura repo existir
- Success criteria objetivos - verificação pass/fail clara

---

## 🎯 Comando Ready-to-Execute para Antigravity

```markdown
@GoogleAntigravity - Implementar DEL-9: Monorepo DDD Foundation

## Contexto Estratégico

Sistema multi-agente jurídico com 3 agentes especializados (Questionador, Estruturador, Organizador) comunicando via Redis Streams. Cada agente é service independente FastAPI seguindo arquitetura hexagonal (domain/application/adapters layers separadas). Porém agentes compartilham schemas JSON formalizados (IntakeDocument, HierarchicalTaskStructure, etc) e utilities validation - duplicar isso seria anti-DRY e causaria desincronização esquemas.

Monorepo centralizado resolve isso permitindo desenvolvimento isolado cada agente mantendo código compartilhado em single source of truth. Mudança em schema propaga automaticamente para todos consumers.

---

## OBJETIVO: Criar Estrutura Monorepo Completa

**O Quê Precisa Acontecer:**

Setup completo monorepo multi-service Python + React incluindo:

1. **Backend Services (3 agentes)** - Cada um com estrutura hexagonal completa
2. **Schemas Compartilhados** - JSON Schemas source of truth versionados
3. **Frontend React** - UI separada para advogados
4. **Docs Centralizados** - README, ADRs, architecture docs
5. **Dev Tooling** - VSCode workspace, Poetry deps, linters config, .gitignore

**Por Quê Fazer Isso:**

Sem estrutura centralizada, cada agente seria repo separado duplicando schemas/utilities ou usando submodules complexos. Monorepo simplifica: um lugar código compartilhado, um comando instala deps todos services, IDE detecta cross-references automaticamente.

Para operador TDAH, simplicidade é crítica - context switching entre múltiplos repos quebraria fluxo. Monorepo mantém tudo one place permitindo foco.

**Estrutura Esperada:**

```

Sistema-Produtividade-Juridica/
├── services/
│   ├── questionador/          # Agente 1
│   │   ├── domain/           # Entities, Value Objects, Domain Services
│   │   ├── application/      # Use Cases
│   │   ├── adapters/         # Port implementations (LLM, Firebase, Redis)
│   │   ├── main.py           # FastAPI app entry
│   │   └── pyproject.toml    # Poetry deps específicos
│   ├── estruturador/          # Agente 2
│   │   └── [mesma estrutura]
│   └── organizador/           # Agente 3
│       └── [mesma estrutura]
├── schemas/
│   ├── v1/                    # JSON Schemas formalizados
│   │   ├── IntakeDocument.schema.json
│   │   ├── HierarchicalTaskStructure.schema.json
│   │   ├── ExecutableSchedule.schema.json
│   │   └── RedisMessageEnvelope.schema.json
│   ├── _examples/             # Example JSONs para cada schema
│   └── codegen/               # Auto-generated Python/TypeScript types
├── shared/
│   ├── validation/            # Schema validation utilities
│   ├── ports/                 # Port interfaces (LLMPort, PersistencePort, etc)
│   └── utils/                 # Shared helpers
├── frontend/
│   ├── src/                   # React components
│   ├── public/
│   └── package.json
├── docs/
│   ├── README.md              # Project overview
│   ├── ARCHITECTURE.md        # Technical architecture
│   ├── CHANGELOG.md           # Release notes
│   └── relatorios/            # Session logs, audits, insights
├── .vscode/
│   └── workspace.code-workspace  # Multi-root workspace config
├── pyproject.toml             # Root Poetry config (shared deps)
├── .gitignore
└── docker-compose.yml         # Placeholder (implementado em DEL-10)

```

**Acceptance Criteria Objetivos:**

- [ ] Estrutura diretórios criada conforme acima
- [ ] Poetry environments criados para cada service (questionador/estruturador/organizador)
- [ ] VSCode workspace detecta 4+ roots (services × 3 + frontend)
- [ ] .gitignore exclui `__pycache__`, `*.pyc`, `node_modules`, `.env`, `venv/`
- [ ] README.md base documenta o quê é o projeto, como instalar deps, como rodar localmente
- [ ] Cada service possui `pyproject.toml` com deps mínimas (fastapi, pydantic, firebase-admin, etc)

**Dependencies:** Nenhuma (primeira issue Onda 1)

**Testing Strategy:**

Manual validation via terminal:
```bash
tree -L 3 .  # Mostra estrutura criada
cd services/questionador && poetry install  # Deps instalam sem erro
cd ../../frontend && npm install  # Frontend deps OK
code workspace.code-workspace  # VSCode abre multi-root
```

**Skills CORE.md Necessárias:**

- Architecture (Section 1.2): Hexagonal architecture directory structure, DDD patterns
- Backend (Section 1.4): FastAPI project organization, Python packaging best practices
- Dependency Management (Section 1.11): Poetry pyproject.toml configuration, virtual environments

---

## Autonomia de Execução

Você decide:

- Nomes exatos de subdiretórios (ex: `adapters/` vs `infrastructure/`)
- Deps exatas em cada `pyproject.toml` (versões específicas vs ranges)
- Conteúdo exato do README base (nível de detalhe)
- VSCode workspace settings adicionais (linters, formatters)

Princípios guia:

- Simplicidade >> features complexas
- Estrutura clara >> clever organization
- README funcional >> comprehensive documentation (detalhes vem depois)

Report deliverables com paths criados + quaisquer decisões autônomas tomadas.

---

**Tempo Estimado:** <1 hora  
**Labels:** `implementation` `complexity:low` `layer:infrastructure` `priority:critical` `wave:0-foundation`  
**Linear:** [DEL-9](https://linear.app/delduquestudio/issue/DEL-9/infra-001-create-monorepo-structure-ddd)

```

---

## ⚡ Quick Start Checklist

Ao iniciar sessão 2026-01-21 20:00:

1. ✅ Abrir Linear → Filtrar `wave:0-foundation priority:critical`
2. ✅ Abrir DEL-9 → Ler acceptance criteria
3. ✅ Copiar comando acima → Enviar para Antigravity
4. ✅ Deixar Antigravity executar autonomamente
5. ✅ Validar deliverables (tree, poetry install, VSCode workspace)
6. ✅ Marcar DEL-9 Done → Escolher próxima (DEL-10 Docker ou DEL-7 Firebase)

**Tempo Cold-Start Esperado:** <2 minutos até trabalho produtivo iniciar

---

## 📋 Próximas Issues Após DEL-9

**Todas Phase 1 ficam desbloqueadas após monorepo existir:**

- **DEL-10** (Docker Compose) - Medium complexity, crítico para local dev
- **DEL-7** (Firebase Setup) - Medium complexity, backend persistence
- **DEL-8** (Gemini API) - Medium complexity, LLM integration

**Sugestão Sequência:**
1. DEL-9 (monorepo) ← **COMEÇAR AQUI**
2. DEL-7 + DEL-8 paralelos (Firebase + Gemini setup não dependem um do outro)
3. DEL-10 (Docker) último Phase 1 porque orquestra tudo

Após Phase 1 completa → Phase 2 schemas desbloqueados

---

**Arquivo Criado:** `C:\DEV\Sistema-Produtividade-Juridica\docs\proxima-sessao-2026-01-21.md`  
**Última Atualização:** 2026-01-20 02:07
