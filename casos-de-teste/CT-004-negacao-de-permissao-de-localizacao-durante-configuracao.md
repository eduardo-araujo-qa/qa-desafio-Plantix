# CT-004 — Negacao de permissao de localizacao durante configuracao

## 1. Identificação

- **ID:** CT-004
- **Título:** Negacao de permissao de localizacao durante configuracao
- **Módulo:** Onboarding e Perfil
- **Tipo de teste:** Compatibilidade / Usabilidade
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema trata adequadamente o cenário negativo de "negacao de permissao de localizacao durante configuracao" no módulo Onboarding e Perfil, bloqueando ou sinalizando a condição inválida conforme esperado.

## 3. Pré-condição

App solicitando acesso ao GPS pela primeira vez.

## 4. Dados de teste

- **Cenário / Tipo:** Negacao de permissao de localizacao durante configuracao (Negativo)
- **Parâmetros / Entradas:** conforme descrito na pré-condição (App solicitando acesso ao GPS pela primeira vez) e nos passos de execução.

## 5. Passos para execução

1. Tocar em Negar permissao de localizacao.
2. Tentar acessar previsao do tempo.
6. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

App nao trava e exibe orientacao clara para inserir cidade manualmente ou ativar GPS.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema apresentou o comportamento esperado: app nao trava e exibe orientacao clara para inserir cidade manualmente ou ativar GPS.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado para o cenário (negativo).

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

A execução do caso de teste CT-004 foi validada com sucesso, confirmando que o comportamento do sistema atendeu ao resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Bug relacionado: Nenhum
- Reteste após correção: Não aplicável
- Resultado final: PASS
