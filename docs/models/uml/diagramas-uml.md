# Diagramas UML

Diagramas do sistema nassauTickets, de acordo com o que está implementado. Eles complementam os requisitos (`docs/requirements/requisitos.md`) e o modelo de dados (`docs/mer/mer.md`).

## 1. Casos de uso

Os atores correspondem aos agentes do enunciado: o cliente (AC), o atendente (AA) e o gestor, que é um atendente com perfil adicional. O Agente Sistema (AS) executa as regras internamente e por isso aparece nos casos de uso como o próprio sistema.

```mermaid
flowchart LR
    AC([Cliente - AC])
    AA([Atendente - AA])
    GE([Gestor])

    subgraph SIS["Sistema nassauTickets"]
        UC1("Emitir senha no totem")
        UC2("Consultar painel de chamadas")
        UC3("Fazer login")
        UC4("Chamar próxima senha")
        UC5("Iniciar atendimento")
        UC6("Finalizar atendimento")
        UC7("Chamar novamente")
        UC8("Registrar não comparecimento")
        UC9("Consultar relatórios e auditoria")
        UC10("Encerrar expediente e descartar senhas")
    end

    AC --> UC1
    AC --> UC2
    AA --> UC3
    AA --> UC4
    AA --> UC5
    AA --> UC6
    AA --> UC7
    AA --> UC8
    GE --> UC3
    GE --> UC9
    GE --> UC10
```

Observações:

- O cliente é anônimo: não faz login nem informa dados pessoais.
- O gestor também atende, ou seja, tem acesso a todos os casos de uso do atendente.
- O descarte das senhas que sobraram na fila ocorre automaticamente depois das 17h, e o gestor pode forçá-lo.

## 2. Máquina de estados da senha

Cada transição é feita pelo backend, que rejeita ações fora desta ordem (resposta 409).

```mermaid
stateDiagram-v2
    state "NÃO_COMPARECEU" as NAO_COMPARECEU

    [*] --> EMITIDA : cliente retira a senha
    EMITIDA --> AGUARDANDO : senha entra na fila
    AGUARDANDO --> CHAMADA : atendente chama a próxima
    CHAMADA --> CHAMADA_NOVAMENTE : chamar novamente
    CHAMADA --> EM_ATENDIMENTO : iniciar atendimento
    CHAMADA_NOVAMENTE --> EM_ATENDIMENTO : iniciar atendimento
    CHAMADA_NOVAMENTE --> NAO_COMPARECEU : cliente não compareceu
    EM_ATENDIMENTO --> ATENDIDA : finalizar atendimento
    ATENDIDA --> [*]
    NAO_COMPARECEU --> [*]

    note right of AGUARDANDO : Ao fim do expediente a senha segue AGUARDANDO e recebe a data de descarte
```

Observações:

- São no máximo duas chamadas: `CHAMADA` e `CHAMADA_NOVAMENTE`.
- O abandono (`NÃO_COMPARECEU`) só é possível depois da segunda chamada e é registrado pelo atendente.
- Cada mudança de estado grava uma linha em `senha_historico`, que alimenta o relatório de auditoria.
- No banco, o estado é gravado como `NAO_COMPARECEU`, sem acento.

## 3. Diagrama de sequência: chamar a próxima senha

Mostra a parte mais delicada do sistema: a escolha da senha, que precisa ser segura quando dois guichês pedem ao mesmo tempo.

```mermaid
sequenceDiagram
    actor AA as Atendente
    participant FE as Frontend React
    participant API as Backend Flask
    participant DB as MySQL
    participant PN as Painel

    AA->>FE: Clica em Chamar próxima senha
    FE->>API: POST /api/chamadas/proxima com token e guichê
    API->>API: Valida o token e o horário do expediente
    API->>DB: GET_LOCK da fila
    Note over API,DB: Só um guichê escolhe por vez
    API->>DB: Verifica se o atendente tem senha em aberto
    API->>DB: Consulta o último tipo chamado no dia
    API->>DB: Seleciona a primeira senha AGUARDANDO pelo ciclo SP, SE ou SG
    API->>DB: Atualiza a senha para CHAMADA e grava o atendimento e o histórico
    API->>DB: RELEASE_LOCK
    API-->>FE: 200 com a senha chamada
    FE-->>AA: Exibe a senha e as ações do atendimento

    loop a cada 3 segundos
        PN->>API: GET /api/painel
        API-->>PN: 5 últimas senhas chamadas
    end
    PN->>PN: Fala a prioridade, a senha e o guichê
```

Observações:

- Se a fila estiver vazia, a resposta é 404. Se o atendente ainda tem uma senha aberta, é 409. Se outro guichê estiver escolhendo no mesmo instante e a trava não liberar, é 503.
- O ciclo de prioridade é `SP → SE|SG → SP → SE|SG`, calculado a partir do último tipo chamado no dia, direto do banco.
- O painel nunca mostra a próxima senha, somente as últimas chamadas.
