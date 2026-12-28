# Grau zero

| Versão | Responsável | Status |
|---|---|---|
| 0.1 | ${{ values.owner }} | Rascunho |

## Visão e objetivos

[Qual problema o sistema resolve, para quem, e como medir o sucesso.]

## Escopo

- **Dentro:** [capacidades]
- **Fora:** [o que não será feito]

## Stakeholders

| Nome ou área | Interesse | Responsabilidade |
|---|---|---|
| [nome] | [interesse] | [responsabilidade] |

## Requisitos funcionais principais

1. [requisito]

## Requisitos não funcionais

| Atributo | Meta mensurável |
|---|---|
| Disponibilidade | [ex.: 99,9% ao mês] |
| Latência | [ex.: p95 < 300 ms] |
| Volume | [ex.: req/s, GB/mês] |
| Recuperação | [RTO e RPO] |
| Segurança e LGPD | [classificação dos dados] |

## Restrições e premissas

- **Restrições:** [tecnologia, prazo, orçamento, regulação]
- **Premissas:** [o que se assume como verdadeiro]

## Arquitetura inicial

```mermaid
flowchart LR
    U[Usuário] --> S[Sistema]
    S --> D[(Dados)]
    S --> E[Sistema externo]
```

## Stack proposta

| Camada | Tecnologia | Justificativa |
|---|---|---|
| [camada] | [tecnologia] | [motivo ou ADR] |

## Riscos e questões em aberto

| Item | Impacto | Responsável |
|---|---|---|
| [item] | [impacto] | [nome] |

## Roadmap inicial

| Marco | Entrega | Data alvo |
|---|---|---|
| MVP | [entrega] | [data] |
