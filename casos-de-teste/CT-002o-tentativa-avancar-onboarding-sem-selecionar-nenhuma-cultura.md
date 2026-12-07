# CT-002o — Tentativa de avancar onboarding sem selecionar nenhuma cultura

## 1. Identificação

- **ID:** CT-002
- **Título:** Tentativa de avancar onboarding sem selecionar nenhuma cultura
- **Módulo:** Onboarding e Perfil
- **Tipo de teste:** Regra de Negocio / Particao de Equivalencia
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "tentativa de avancar onboarding sem selecionar nenhuma cultura" no módulo Onboarding e Perfil, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Estar na tela de selecao de culturas.

## 4. Dados de teste

- **Cenário / Tipo:** Tentativa de avancar onboarding sem selecionar nenhuma cultura (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Estar na tela de selecao de culturas) e nos passos de execução.

## 5. Passos para execução

1. Nao selecionar nenhuma cultura.
2. Tocar no botao Avancar/Concluir.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

O sistema bloqueia o avanco e solicita que ao menos uma cultura seja selecionada.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: o sistema bloqueia o avanco e solicita que ao menos uma cultura seja selecionada.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-002 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS

---
