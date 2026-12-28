# C4 nível 2: Contêineres

```mermaid
flowchart TB
    U["Usuário"] --> W
    subgraph sistema["Sistema"]
        W["Web App [tecnologia]"] -->|HTTPS| A["API [tecnologia]"]
        A --> B[("Banco [tecnologia]")]
        A --> F[["Fila [tecnologia]"]]
    end
```

| Contêiner | Responsabilidade | Tecnologia | Time dono |
|---|---|---|---|
| [nome] | [responsabilidade] | [tecnologia] | [time] |
