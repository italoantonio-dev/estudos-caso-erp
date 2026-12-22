# Trava de vencimento em boleto/DDA

## Problema

Boleto recebido por DDA (Débito Direto Autorizado) com data ou valor divergente do título financeiro. Se o sistema vincula o boleto ao título e, pior, sobrescreve a data de vencimento do financeiro com a data do boleto, o fluxo de caixa passa a mentir: título que vencia dia 10 "passa" a vencer dia 15, a programação de pagamento muda sem ninguém decidir, e o erro só aparece quando o fornecedor cobra ou o caixa não fecha.

## Contexto

DDA entrega o boleto eletronicamente a partir do CPF/CNPJ do pagador. É ótimo pra não perder boleto, mas o boleto é um documento do emissor — pode vir com data renegociada por telefone, valor com desconto não lançado, ou simplesmente errado. O título financeiro, por outro lado, é o registro interno do compromisso, com vencimento negociado e aprovado. Os dois nem sempre contam a mesma história, e é aí que a automação precisa de regra, não de pressa.

## Regra central

**Divergiu, não vincula. Vinculou, nunca altera a data de vencimento do financeiro.**

A data do financeiro é a fonte da verdade do compromisso. O boleto é evidência de cobrança, não ordem de alteração. Se as datas divergem, isso é uma decisão humana (renegociação? erro do emissor? lançamento errado?), não um `UPDATE` automático.

## Método de match

1. **Código de barras primeiro.** É a chave forte: identifica o boleto de forma única. Se o código confere com um título, o candidato está encontrado.
2. **Chave composta como candidato, nunca como certeza.** Sem código de barras (ou sem match por ele), combina-se fornecedor + valor + vencimento aproximado + número do documento. Isso gera *candidatos*, não vínculos.
3. **Ambiguidade vai pra humano.** Dois títulos possíveis, valor igual em meses diferentes, fornecedor com vários títulos abertos: fila humana com os candidatos lado a lado. Automação que chuta em financeiro gera retrabalho maior que o manual.
4. **Conferência final antes de vincular.** Mesmo com match forte, data e valor precisam ser iguais aos do financeiro. Divergiu qualquer um dos dois, não vincula — vai pra fila com o motivo registrado.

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

## Casos de borda

- **Boleto duplicado:** mesmo código de barras recebido duas vezes. O segundo não vincula de novo; registra como duplicado.
- **Título já baixado:** boleto chega depois do pagamento por outro meio. Não vincula, não reabre título; alerta pra conferir se não houve pagamento em dobro.
- **Valor com centavos de diferença:** arredondamento, juros ou desconto. Continua sendo divergência — a tolerância, se existir, é regra explícita e aprovada, nunca implícita no código.
- **Renegociação legítima:** a data nova está certa e o financeiro está velho. Quem altera é a pessoa, no financeiro, com registro. A automação só apontou o caminho.

## Matriz de testes

| Cenário | Resultado esperado |
|---|---|
| Data e valor iguais | Vincula, vencimento intacto |
| Data divergente | Não vincula, fila humana com motivo |
| Valor divergente | Não vincula, fila humana com motivo |
| Dois candidatos pela chave composta | Fila humana, sem chute |
| Boleto duplicado | Registra duplicidade, não vincula de novo |
| Título já baixado | Não vincula, alerta de possível pagamento em dobro |
| Vinculado | Auditoria grava quem/quando/qual regra |

## Aprendizado

Automação financeira boa é a que sabe parar. Vincular 95% sozinha e mandar 5% pra humano com motivo legível vale mais que vincular 100% e esconder o erro dentro do fluxo de caixa.
