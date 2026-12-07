# CT-008 — Envio de foto totalmente escura desfocada ou sem planta

## 1. Identificação

- **ID:** CT-008
- **Título:** Envio de foto totalmente escura desfocada ou sem planta
- **Módulo:** Diagnostico por Foto
- **Tipo de teste:** Usabilidade / Tratamento de Erro
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "envio de foto totalmente escura desfocada ou sem planta" no módulo Diagnostico por Foto, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Conexao com internet ativa.

## 4. Dados de teste

- **Cenário / Tipo:** Envio de foto totalmente escura desfocada ou sem planta (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Conexao com internet ativa) e nos passos de execução.

## 5. Passos para execução

1. Tirar foto com a lente tampada (tela preta) ou de um objeto aleatorio.
2. Enviar para analise.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

App informa que nao foi possivel identificar uma planta/sintoma e orienta tirar nova foto com boa iluminacao.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: app informa que nao foi possivel identificar uma planta/sintoma e orienta tirar nova foto com boa iluminacao.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-008 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
