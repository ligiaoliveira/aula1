### Diagrama de Sequência ###
```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as APP (FrontEnd)
    participant B as Backend
    participant D as Banco de dados

    U->>A: Clica em "Escolher Endereço"
    A->>B: Solicita endereços (latitude/longitude atual)
    B->>D: Consulta endereços cadastrados
    Note over B: Calcula a distância em KM
    B-->A: Retorna lista de endereços + distâncias
    A-->U: Exibe lista de endereços com KM
