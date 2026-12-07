# CT-016 — Tentativa de calcular sem preencher o campo de tamanho da area

## 1. Identificação

- **ID:** CT-016
- **Título:** Tentativa de calcular sem preencher o campo de tamanho da area
- **Módulo:** Calculadora de Fertilizantes
- **Tipo de teste:** Particao de Equivalencia
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "tentativa de calcular sem preencher o campo de tamanho da area" no módulo Calculadora de Fertilizantes, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Campo de area vazio.

## 4. Dados de teste

- **Cenário / Tipo:** Tentativa de calcular sem preencher o campo de tamanho da area (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Campo de area vazio) e nos passos de execução.

## 5. Passos para execução

1. Selecionar cultura.
2. Deixar campo de area em branco.
3. Tocar em Calcular.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

Botao Calcular permanece desabilitado ou exibe mensagem de campo obrigatorio.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: botao Calcular permanece desabilitado ou exibe mensagem de campo obrigatorio.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-016 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
