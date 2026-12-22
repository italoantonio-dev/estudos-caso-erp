# Trava de vencimento em boleto/DDA
Problema: boleto recebido por DDA com data ou valor divergente do título financeiro.
Regra: divergiu, não vincula. Vinculou, nunca altera a data de vencimento do financeiro.
Método: match por código de barras primeiro; chave composta é candidato; ambíguo vai pra humano.
Aprendizado: automação financeira boa é a que sabe parar.

## Diagrama
```mermaid
flowchart TD
  A[Boleto DDA recebido] --> B{Código de barras confere?}
  B -- sim --> C{Data e valor iguais ao financeiro?}
  B -- não --> D[Candidato por chave composta]
  D --> E{Único e sem ambiguidade?}
  E -- não --> F[Fila humana]
  E -- sim --> C
  C -- sim --> G[Vincula sem alterar vencimento]
  C -- não --> F
  G --> H[Auditoria: quem, quando, regra]
```
## Matriz de testes: igual vincula; data divergente não vincula; valor divergente não vincula; duplicado fila humana; já baixado não vincula.
