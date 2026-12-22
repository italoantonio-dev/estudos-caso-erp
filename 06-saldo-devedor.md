# Relatório de saldo devedor
Problema: contas a pagar por vencimento não mostra o tamanho real da dívida.
Desenho: saldo aberto com baixas parciais, filtros de empresa, parceiro, data de corte e situação.
Cuidado: corte retroativo exige somar só baixas até o corte.

## Diagrama
```mermaid
flowchart LR
  A[Títulos] --> B[Saldo (fórmula)]
  B --> C[Filtros]
  C --> D[Relatório validado]
```
## Regras
- Corte retroativo: só baixas até o corte.
- Vencido e a vencer separados.










