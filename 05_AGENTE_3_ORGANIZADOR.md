# AGENTE 3: ORGANIZADOR
## Especificação Técnica Completa

---

## RESPONSABILIDADE E PROPÓSITO

O Organizador transforma Hierarchical Task Structures aprovadas em agendas executáveis distribuindo tarefas temporalmente de forma inteligente. Ele aplica heurísticas de priorização considerando urgência/valor/risco, aprende tempos reais de conclusão, detecta conflitos de sobrecarga, gera sugestões em linguagem natural, e adapta continuamente baseado em interações do usuário.

---

## ARQUITETURA INTERNA

### Domain Layer

**Entities**
- `ExecutableSchedule`: Agenda completa. Schema detalhado no Briefing Executivo
- `ScheduleDay`: Dia específico com tasks alocadas
- `ScheduledTask`: Tarefa alocada com bloco visual, prioridade, status
- `Conflict`: Problema detectado (overload, dependency violation)
- `Suggestion`: Reorganização proposta

**Value Objects**
- `VisualBlockSize`: Enum (Small, Medium, Large, XLarge)
- `TaskStatus`: Enum (Planned, InProgress, Completed, Deferred)
- `ConflictType`: Enum (Overload, Dependency_Violation, Fixed_Time_Conflict)

**Domain Services**
- `PriorityCalculator`: Calcula priority_score baseado em urgência, valor, risco
- `TemporalDistributor`: Distribui tasks ao longo de timeline respeitando constraints
- `ConflictDetector`: Identifica sobrecargas e violações de dependências
- `SuggestionGenerator`: Gera reorganizações em linguagem natural
- `LearningEngine`: Atualiza learning_data com tempos reais

**Ports**
- `PersistencePort`: save_schedule(schedule), get_learning_data(user_id)
- `MessageQueuePort`: subscribe(queue, callback)

