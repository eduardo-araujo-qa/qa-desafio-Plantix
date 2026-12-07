# CT-022 — Verificacao de recomendacao de pulverizacao baseada no clima

## 1. Identificação

- **ID:** CT-022
- **Título:** Verificacao de recomendacao de pulverizacao baseada no clima
- **Módulo:** Clima e Alertas
- **Tipo de teste:** Regra de Negocio / Tabela de Decisao
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema executa corretamente o cenário de "verificacao de recomendacao de pulverizacao baseada no clima" no módulo Clima e Alertas, atendendo ao comportamento esperado.

## 3. Pré-condição

Previsao do tempo carregada.

## 4. Dados de teste

- **Cenário / Tipo:** Verificacao de recomendacao de pulverizacao baseada no clima (Positivo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Previsao do tempo carregada) e nos passos de execução.

## 5. Passos para execução

1. Verificar indicador de condicoes para pulverizacao no card climatico.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

App indica se o horario e favoravel ou desfavoravel com base em vento e chuva.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: app indica se o horario e favoravel ou desfavoravel com base em vento e chuva.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (positivo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-022 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
