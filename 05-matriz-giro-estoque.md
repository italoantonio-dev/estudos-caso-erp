# Matriz de giro de estoque

## Problema

Inventário que conta tudo com o mesmo esforço — ou que conta uma parte e apresenta o resultado como se fosse o todo — gera dois prejuízos: tempo gasto contando item que quase não gira, e decisão tomada sobre número que não declara sua cobertura. Estoque "conferido" que na verdade foi amostrado sem dizer é pior que estoque sabidamente parcial.

## Contexto

Em operação com muitos SKUs, contar 100% com frequência é inviável. A curva ABC separa o que importa: poucos itens concentram a maior parte do giro e do valor (classe A), o meio é B, e a cauda longa é C. O desenho do inventário usa essa curva pra gastar esforço onde o erro custa caro — e declara, no relatório, o que foi contado e o que não foi.

## Desenho

**Curva ABC por empresa e local, classe A contada, cobertura financeira total declarada.**

- A curva é calculada por empresa e por local de estoque: o item A numa filial pode ser C em outra, e tratar como igual distorce a contagem.
- Classe A: contagem total. Classes B e C: amostragem declarada, com critério explícito (rotatividade, tempo sem contagem, divergência anterior).
- O relatório mostra a **cobertura financeira**: quanto do valor total do estoque foi efetivamente conferido. "Contamos 92% do valor, 40% dos itens" é uma frase honesta e útil; "inventário realizado" não é.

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

- **Ausência de linha não é zero.** Item sem movimentação ou sem registro no corte não pode virar saldo zero no relatório. Ausência é ausência: aparece como "sem registro", pra investigação, não como número.
- **Custo histórico do corte.** A valoração usa o custo da data do corte, não o custo de hoje. Recalcular inventário antigo com custo atual muda o passado e quebra a comparação entre períodos.
- **Corte congelado.** O inventário é uma foto de um instante: movimentações durante a contagem precisam de regra (congelar, registrar à parte, reconciliar), senão a foto sai borrada.
- **Divergência com destino.** Diferença encontrada gera ajuste com motivo (quebra, erro de lançamento, furto investigado), não só correção silenciosa do saldo.

## Casos de borda

- **Item A sem giro no período:** continua A pelo valor parado; giro baixo com valor alto é justamente o que precisa ser conferido.
- **Item novo sem histórico:** sem curva calculável, entra por regra padrão declarada (ex.: tratado como B até ter histórico), não some do inventário.
- **Saldo negativo no sistema:** sinal de lançamento errado; a contagem física não "corrige" sem investigar a causa.

## Testes que eu faria

| Cenário | Resultado esperado |
|---|---|
| Curva por empresa/local | Mesmo SKU em classes diferentes por local |
| Item sem registro no corte | Aparece como ausência, nunca zero |
| Relatório final | Cobertura em valor e em itens declarada |
| Custo alterado após o corte | Inventário mantém custo histórico |
| Divergência de contagem | Ajuste com motivo registrado |

## Aprendizado

Inventário bom declara o que não contou. Cobertura honesta vale mais que precisão fingida — quem decide com o relatório precisa saber onde o número é fato e onde é estimativa.
