# Validação de parceiro de risco
Problema: venda aberta pra parceiro com risco conhecido só aparece no financeiro, tarde demais.
Desenho: validação na abertura, motivo legível, exceção autorizada e registrada.
Aprendizado: trava com exceção auditada vira processo.

## Diagrama
```mermaid
flowchart TD
  A[Abertura] --> B{Risco?}
  B -- sim --> C[Bloqueia]
  B -- não --> D[Segue fluxo normal]
  C --> E[Exceção autorizada com aprovador/validade]
  E --> D
```
## Regras
- Validação no backend.
- Exceção auditada.












