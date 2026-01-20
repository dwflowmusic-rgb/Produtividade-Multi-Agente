# AGENTE 1: QUESTIONADOR
## Especificação Técnica Completa

---

## RESPONSABILIDADE E PROPÓSITO

O Questionador é o ponto de entrada do sistema, responsável por transformar conversação natural fluida em documento estruturado contendo todas informações necessárias para processamento subsequente. Ele atua como extrator cognitivo inteligente que adapta perguntas dinamicamente baseado em contexto, detecta ambiguidades, valida informações, e aprende progressivamente quais campos são necessários para cada tipo de demanda através de feedback do Estruturador.

---

## ARQUITETURA INTERNA

### Domain Layer

**Entities**
- `Conversation`: Representa sessão conversacional completa com histórico de mensagens, estado atual, e documentos extraídos. Campos: conversation_id, user_id, started_at, updated_at, status (Active/Complete/Incomplete), messages[], extracted_documents[]
- `Message`: Representa mensagem individual no diálogo. Campos: message_id, role (User/Assistant), content, timestamp, metadata
- `IntakeDocument`: Documento estruturado final produzido. Schema detalhado no Briefing Executivo

**Value Objects**
- `ClientInfo`: Nome completo, CPF validado, nome da mãe, contatos
- `DemandInfo`: Tipo, área legal, serviço macro, descrição, metadados temporais
- `ValidationResult`: Booleano isValid, array de errors

**Domain Services**
- `AmbiguityDetector`: Analisa contexto conversacional identificando inconsistências, informações faltantes, ou múltiplas interpretações possíveis
- `InformationExtractor`: Extrai entidades estruturadas de texto natural usando NER e parsing
- `DocumentBuilder`: Constrói IntakeDocument progressivamente conforme informações são coletadas
- `CPFValidator`: Valida formato e dígitos verificadores de CPF

**Ports (Interfaces)**
- `LLMPort`: generate_completion(prompt, context) -> string
- `PersistencePort`: save_conversation(conv), save_intake_document(doc), get_client_by_cpf(cpf)
- `VectorStorePort`: save_embedding(doc_id, embedding, metadata), search_similar(embedding, k)
- `MessageQueuePort`: publish(queue_name, message)

