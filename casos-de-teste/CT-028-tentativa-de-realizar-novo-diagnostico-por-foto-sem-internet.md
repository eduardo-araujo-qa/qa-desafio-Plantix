# CT-028 — Tentativa de realizar novo diagnostico por foto sem internet

## 1. Identificação

- **ID:** CT-028
- **Título:** Tentativa de realizar novo diagnostico por foto sem internet
- **Módulo:** Offline e Desempenho
- **Tipo de teste:** Transicao de Estados
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "tentativa de realizar novo diagnostico por foto sem internet" no módulo Offline e Desempenho, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Aparelho em Modo Aviao (Offline).

## 4. Dados de teste

- **Cenário / Tipo:** Tentativa de realizar novo diagnostico por foto sem internet (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Aparelho em Modo Aviao (Offline)) e nos passos de execução.

## 5. Passos para execução

1. Selecionar foto da galeria.
2. Tentar enviar para diagnostico.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

App detecta ausencia de rede e exibe aviso claro de que e necessaria conexao para analise.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: app detecta ausencia de rede e exibe aviso claro de que e necessaria conexao para analise.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-028 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
