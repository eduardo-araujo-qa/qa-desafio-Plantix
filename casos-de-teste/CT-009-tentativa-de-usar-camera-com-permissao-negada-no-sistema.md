# CT-009 — Tentativa de usar camera com permissao negada no sistema

## 1. Identificação

- **ID:** CT-009
- **Título:** Tentativa de usar camera com permissao negada no sistema
- **Módulo:** Diagnostico por Foto
- **Tipo de teste:** Compatibilidade / Seguranca
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "tentativa de usar camera com permissao negada no sistema" no módulo Diagnostico por Foto, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Permissao de camera revogada nas configuracoes do Android/iOS.

## 4. Dados de teste

- **Cenário / Tipo:** Tentativa de usar camera com permissao negada no sistema (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Permissao de camera revogada nas configuracoes do Android/iOS) e nos passos de execução.

## 5. Passos para execução

1. Tocar em Tirar uma foto no app.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

App exibe modal explicando a necessidade da permissao com atalho para configuracoes do aparelho.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: app exibe modal explicando a necessidade da permissao com atalho para configuracoes do aparelho.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-009 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
