# CT-029 — Restabelecimento de conexao apos tentativa de uso offline

## 1. Identificação

- **ID:** CT-029
- **Título:** Restabelecimento de conexao apos tentativa de uso offline
- **Módulo:** Offline e Desempenho
- **Tipo de teste:** Transicao de Estados
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema executa corretamente o cenário de "restabelecimento de conexao apos tentativa de uso offline" no módulo Offline e Desempenho, atendendo ao comportamento esperado.

## 3. Pré-condição

App aberto em Modo Aviao exibindo aviso de sem conexao.

## 4. Dados de teste

- **Cenário / Tipo:** Restabelecimento de conexao apos tentativa de uso offline (Positivo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (App aberto em Modo Aviao exibindo aviso de sem conexao) e nos passos de execução.

## 5. Passos para execução

1. Desativar Modo Aviao e conectar ao Wi-Fi/4G.
2. Tocar em Tentar novamente.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

App reconecta automaticamente e carrega os servicos online sem precisar reiniciar.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: app reconecta automaticamente e carrega os servicos online sem precisar reiniciar.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (positivo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-029 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
