# CT-026 — Tentativa de publicar na comunidade sem preencher descricao

## 1. Identificação

- **ID:** CT-026
- **Título:** Tentativa de publicar na comunidade sem preencher descricao
- **Módulo:** Comunidade
- **Tipo de teste:** Particao de Equivalencia
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "tentativa de publicar na comunidade sem preencher descricao" no módulo Comunidade, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Usuario na tela de nova postagem.

## 4. Dados de teste

- **Cenário / Tipo:** Tentativa de publicar na comunidade sem preencher descricao (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Usuario na tela de nova postagem) e nos passos de execução.

## 5. Passos para execução

1. Deixar campo de texto em branco.
2. Tocar em Publicar.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

Sistema bloqueia a publicacao e alerta que e necessario descrever a duvida.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: sistema bloqueia a publicacao e alerta que e necessario descrever a duvida.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-026 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
