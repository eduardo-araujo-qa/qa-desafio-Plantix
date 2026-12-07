# CT-018 — Busca por termo inexistente ou caracteres especiais

## 1. Identificação

- **ID:** CT-018
- **Título:** Busca por termo inexistente ou caracteres especiais
- **Módulo:** Biblioteca e Dicas
- **Tipo de teste:** Particao de Equivalencia
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "busca por termo inexistente ou caracteres especiais" no módulo Biblioteca e Dicas, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Acesso a Biblioteca de Pragas e Doencas.

## 4. Dados de teste

- **Cenário / Tipo:** Busca por termo inexistente ou caracteres especiais (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Acesso a Biblioteca de Pragas e Doencas) e nos passos de execução.

## 5. Passos para execução

1. Digitar xyz123@@@ na barra de busca.
2. Confirmar pesquisa.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

App exibe mensagem amigavel informando que nenhum resultado foi encontrado.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: app exibe mensagem amigavel informando que nenhum resultado foi encontrado.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-018 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
