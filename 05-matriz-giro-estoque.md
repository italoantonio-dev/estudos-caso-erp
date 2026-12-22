# Matriz de giro de estoque
Desenho: curva ABC por empresa e local, classe A contada, cobertura financeira total.
Regra: ausência de linha não é zero. Custo histórico do corte.
Aprendizado: inventário bom declara o que não contou.





## Diagrama
```mermaid
flowchart TD
  A[SKUs] --> B[Curva ABC]
  B --> C[A: contagem total]
  B --> D[B/C: amostragem declarada]
  C --> E[Relatório de cobertura]
  D --> E
```
## Regras
- Ausência não é zero.
- Custo histórico do corte.












