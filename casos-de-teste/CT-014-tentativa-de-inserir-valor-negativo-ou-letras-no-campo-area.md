# CT-014 — Tentativa de inserir valor negativo ou letras no campo area

## 1. Identificação

- **ID:** CT-014
- **Título:** Tentativa de inserir valor negativo ou letras no campo area
- **Módulo:** Calculadora de Fertilizantes
- **Tipo de teste:** Particao de Equivalencia
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "tentativa de inserir valor negativo ou letras no campo area" no módulo Calculadora de Fertilizantes, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Usuario na tela da Calculadora de Fertilizantes.

## 4. Dados de teste

- **Cenário / Tipo:** Tentativa de inserir valor negativo ou letras no campo area (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Usuario na tela da Calculadora de Fertilizantes) e nos passos de execução.

## 5. Passos para execução

1. Tentar digitar -5 ou texto abc no campo numerico de area.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

Teclado numerico bloqueia caracteres alfabeticos e sistema rejeita valores negativos.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: teclado numerico bloqueia caracteres alfabeticos e sistema rejeita valores negativos.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-014 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
