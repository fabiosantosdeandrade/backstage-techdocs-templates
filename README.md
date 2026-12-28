# Templates TechDocs para Backstage

| Template | O que faz |
|---|---|
| Grau zero | Cria o repositório, o baseline e registra o System no catálogo |
| Sistema (C4) | Abre PR com os níveis C4 em `docs/arquitetura/` |
| ADR | Abre PR com um ADR em `docs/adr/` |
| ARB | Abre PR com uma submissão em `docs/arb/` |
| Ata | Abre PR com uma ata em `docs/atas/` |

Comece pelo **Grau zero**; os demais escrevem no repositório criado por ele.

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

Copie para ele `mkdocs.yml`, `docs/` e a anotação `backstage.io/techdocs-ref: dir:.` a partir de `templates/grau-zero/skeleton/`, substituindo as variáveis. Depois use os outros templates normalmente.

O menu do TechDocs é gerado pelas pastas, então não é preciso editar o `mkdocs.yml` a cada documento.
