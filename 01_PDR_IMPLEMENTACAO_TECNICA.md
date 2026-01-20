# PDR - PROCEDIMENTO DE PRÁTICA
## Implementação Técnica Detalhada - Sistema Multi-Agente

---

## 1. VISÃO GERAL DA IMPLEMENTAÇÃO

Este documento especifica em detalhes técnicos completos como implementar o Sistema de Gestão de Produtividade Jurídica Multi-Agente, cobrindo arquitetura de código, estrutura de diretórios, schemas de dados, implementação de cada componente, testes, deployment, e procedimentos operacionais.

### 1.1 Arquitetura Hexagonal - Fundamentos

A arquitetura hexagonal organiza o código em camadas concêntricas onde o núcleo (core domain) contém lógica de negócio pura sem dependências externas, e adapters na periferia traduzem entre o core e o mundo externo. O princípio fundamental é inversão de dependências: o core define interfaces (ports) que adapters implementam, ao invés de core depender de implementações concretas.

Cada agente segue estrutura de três camadas: Domain layer contém entities (objetos de negócio como IntakeDocument, TaskNode, Schedule), value objects (tipos imutáveis como ClientInfo, TemporalMetadata), domain services (lógica de negócio complexa como HierarchyBuilder, PriorityCalculator), e ports (interfaces abstratas como LLMPort, PersistencePort). Application layer contém use cases (orquestrações de alto nível como ProcessConversationUseCase, GenerateScheduleUseCase) que coordenam domain services e ports para implementar funcionalidades completas. Adapter layer contém implementações concretas de ports como GeminiLLMAdapter, FirestorePersistenceAdapter, RedisMessageQueueAdapter, e entry points como FastAPI routes e message consumers.

