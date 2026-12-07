# CT-007 — Tentativa de enviar arquivo com formato nao suportado

## 1. Identificação

- **ID:** CT-007
- **Título:** Tentativa de enviar arquivo com formato nao suportado
- **Módulo:** Diagnostico por Foto
- **Tipo de teste:** Particao de Equivalencia
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "tentativa de enviar arquivo com formato nao suportado" no módulo Diagnostico por Foto, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

Arquivo .pdf ou video .mp4 salvo no aparelho.

## 4. Dados de teste

- **Cenário / Tipo:** Tentativa de enviar arquivo com formato nao suportado (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (Arquivo .pdf ou video .mp4 salvo no aparelho) e nos passos de execução.

## 5. Passos para execução

1. Abrir seletor de arquivos na galeria.
2. Tentar selecionar arquivo .pdf ou .mp4.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

Sistema nao permite selecionar o formato invalido ou exibe mensagem de arquivo nao suportado.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: sistema nao permite selecionar o formato invalido ou exibe mensagem de arquivo nao suportado.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-007 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
