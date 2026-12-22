# Conciliação financeira com histórico
Problema: conciliar sem histórico legível vira adivinhação.
Desenho: histórico padronizado, origem, documento e regra de match. Divergência classificada, nunca forçada.
Aprendizado: conciliação é problema de dado antes de ser problema de tela.

## Diagrama
```mermaid
flowchart LR
  A[Extrato + financeiro] --> B{Match?}
  B -- sim --> C[Conciliado]
  B -- não --> D[Divergência classificada]
  D --> E[Fila humana]
```
## Regras
- Histórico padronizado.
- Divergência nunca forçada.











