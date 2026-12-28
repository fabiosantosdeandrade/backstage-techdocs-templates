# Templates TechDocs para Backstage

| Template | O que faz |
|---|---|
| Grau zero | Cria um repositório privado e registra o System no catálogo, ou abre PR para editar um repositório existente |
| Sistema (C4) | Abre PR com os níveis C4 em `docs/arquitetura/` |
| ADR | Abre PR com um ADR em `docs/adr/` |
| ARB | Abre PR com uma submissão em `docs/arb/` |
| Ata | Abre PR com uma ata em `docs/atas/` |

Comece pelo **Grau zero**; escolha criar um repositório novo ou abrir um PR para um repositório existente. Os demais templates escrevem no repositório selecionado.

## Instalação

1. Suba esta pasta para um repositório Git.
2. No `app-config.yaml`:

```yaml
catalog:
  locations:
    - type: url
      target: https://github.com/SUA-ORG/SEU-REPO/blob/main/catalog-info.yaml
      rules:
        - allow: [Location, Template]
```

3. Requisitos: integração GitHub configurada e o módulo `@backstage/plugin-scaffolder-backend-module-github`.
4. Para os diagramas Mermaid aparecerem, instale o addon `backstage-plugin-techdocs-addon-mermaid` no app.
5. Ajuste o `owner` dos templates (`group:default/arquitetura`) para um grupo real.

## Repositório que já existe

O baseline do Grau zero permanece em um único documento, `docs/grau-zero.md`. Os demais templates continuam adicionando documentos em suas pastas, como uma ata por arquivo em `docs/atas/`.

Ao criar um repositório novo, o template o deixa privado e registra o `System` no catálogo. Ao editar um repositório existente, ele abre um pull request com a documentação; revise e integre o PR para publicar as alterações.
