# AGENTE 2: ESTRUTURADOR
## Especificação Técnica Completa

---

## RESPONSABILIDADE E PROPÓSITO

O Estruturador recebe Intake Documents e os transforma em hierarquias semânticas consistentes organizando informações por cliente, divisão Jurídico/Administrativo, áreas de direito, serviços macro, e microtarefas. Ele aplica regras de canonicalização garantindo consistência, infere microtarefas implícitas, calcula estimated efforts, e aprende com correções manuais do usuário.

---

## ARQUITETURA INTERNA

### Domain Layer

**Entities**
- `HierarchicalTaskStructure`: Estrutura de árvore completa. Schema detalhado no Briefing Executivo
- `TaskNode`: Nó individual na hierarquia com id, tipo, label, parent, children, metadata
- `Correction`: Registro de edição manual do usuário para aprendizado

**Value Objects**
- `NodeType`: Enum (Client, Category, Service, Microtask)
- `EstimatedEffort`: Enum (Small, Medium, Large, XLarge)
- `Urgency`: Enum (Alta, Media, Baixa)

**Domain Services**
- `HierarchyBuilder`: Constrói árvore a partir de Intake Document aplicando regras semânticas
- `Canonicalizer`: Normaliza labels para formas padrão (ex: "fazer procuração" → "Procuração")
- `EffortEstimator`: Calcula estimated_effort baseado em tipo de serviço e histórico
- `MicrotaskInferrer`: Detecta microtarefas implícitas (ex: "Procuração" implica "Coletar Documentos")
- `HierarchyValidator`: Valida que árvore é bem formada sem ciclos

**Ports**
- `LLMPort`: generate_hierarchy(intake_doc, examples) -> nodes[]
- `PersistencePort`: save_structure(structure), get_structures_by_service(service_macro)
- `VectorStorePort`: search_similar_structures(embedding, k)
- `MessageQueuePort`: publish(queue, message), subscribe(queue, callback)

