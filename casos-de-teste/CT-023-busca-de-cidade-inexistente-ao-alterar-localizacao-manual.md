# CT-023 — Busca de cidade inexistente ao alterar localizacao manual

## 1. Identificação

- **ID:** CT-023
- **Título:** Busca de cidade inexistente ao alterar localizacao manual
- **Módulo:** Clima e Alertas
- **Tipo de teste:** Particao de Equivalencia
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "busca de cidade inexistente ao alterar localizacao manual" no módulo Clima e Alertas, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Tela de selecao manual de cidade.

## 4. Dados de teste

- **Cenário / Tipo:** Busca de cidade inexistente ao alterar localizacao manual (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Tela de selecao manual de cidade) e nos passos de execução.

## 5. Passos para execução

1. Digitar nome de municipio ficticio.
2. Aguardar sugestoes.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

Sistema nao exibe resultados invalidos e mantem a localizacao anterior salva.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: sistema nao exibe resultados invalidos e mantem a localizacao anterior salva.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-023 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
