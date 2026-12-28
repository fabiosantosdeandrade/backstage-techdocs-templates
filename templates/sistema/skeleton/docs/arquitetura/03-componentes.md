# C4 nível 3: Componentes

Detalhe apenas os contêineres complexos.

```mermaid
flowchart LR
    subgraph api["Contêiner: API"]
        C["Controller"] --> S["Serviço de domínio"] --> R["Repositório"]
    end
    R --> B[("Banco")]
```

| Componente | Responsabilidade | Interfaces |
|---|---|---|
| [nome] | [responsabilidade] | [contratos] |
