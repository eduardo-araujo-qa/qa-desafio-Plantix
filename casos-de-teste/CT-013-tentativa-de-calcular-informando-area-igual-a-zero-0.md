# CT-013 — Tentativa de calcular informando area igual a zero (0)

## 1. Identificação

- **ID:** CT-013
- **Título:** Tentativa de calcular informando area igual a zero (0)
- **Módulo:** Calculadora de Fertilizantes
- **Tipo de teste:** Analise de Valor Limite
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "tentativa de calcular informando area igual a zero (0)" no módulo Calculadora de Fertilizantes, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Usuario na tela da Calculadora de Fertilizantes.

## 4. Dados de teste

- **Cenário / Tipo:** Tentativa de calcular informando area igual a zero (0) (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Usuario na tela da Calculadora de Fertilizantes) e nos passos de execução.

## 5. Passos para execução

1. Selecionar cultura.
2. Digitar 0 no campo tamanho da area.
3. Tocar em Calcular.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

Sistema impede o calculo ou exibe alerta solicitando valor maior que zero.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: sistema impede o calculo ou exibe alerta solicitando valor maior que zero.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-013 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
