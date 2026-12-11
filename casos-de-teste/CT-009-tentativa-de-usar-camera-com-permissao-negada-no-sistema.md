# CT-009 — Tentativa de usar camera com permissao negada no sistema

## 1. Identificação

- **ID:** CT-009
- **Título:** Tentativa de usar camera com permissao negada no sistema
- **Módulo:** Diagnostico por Foto
- **Tipo de teste:** Compatibilidade / Seguranca
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA (Desafio Plantix)
- **Status final:** APROVADO (PASS — sem abertura de bug)

## 2. Objetivo

Verificar como o Plantix reage quando o acesso à câmera está bloqueado no Android e diferenciar o fluxo de negação da permissão temporária da sessão.

## 3. Pré-condição

• Aplicativo Plantix instalado em smartphone Android.
• Permissão de câmera revogada nas configurações do sistema antes de iniciar a validação de negação.

## 4. Dados de teste

• **Permissão testada:** Câmera do sistema operacional (Não permitir vs. Apenas esta vez).
• **Ação no app:** Botão "Tirar uma foto".

## 5. Passos para execução

1. Revogar a permissão de câmera do Plantix nas configurações do Android.
2. Abrir o app e tocar em "Tirar uma foto".
3. Registrar a diferença entre conceder "Apenas esta vez" na mesma sessão e negar a permissão.
4. Com a permissão negada, tocar novamente em "Tirar uma foto".
5. Verificar se o app evita fechamento inesperado e orienta a liberação nas configurações.

## 6. Resultado esperado

O app não deve travar nem abrir a câmera sem autorização; com a permissão negada, deve explicar por que precisa do recurso e oferecer caminho para as configurações do aparelho.

## 7. Resultado obtido

• Ao revogar a permissão com o app aberto e escolher "Apenas esta vez", a primeira captura funcionou e o retorno imediato a "Tirar uma foto" abriu a câmera sem novo diálogo.
• Esse comportamento vem da permissão temporária do Android (válida pela sessão ativa, não por uma única foto), e não de falha do Plantix.
• Na validação com permissão negada, o app tratou o bloqueio sem travar e orientou a liberação nas configurações.

## 8. Resultado da execução

Status: APROVADO (PASS)
O comportamento observado respeitou o modelo de permissões do Android e o tratamento esperado no aplicativo.

## 9. Reteste após correção (quando aplicável)

Não aplicável na execução inicial (cenário aprovado diretamente na primeira execução).

## 10. Conclusão

Cenário aprovado sem abertura de defeito. O registro evita inflar o backlog com comportamento nativo do Android e mantém as métricas da rodada intactas.

Histórico de execução:
• Execução inicial: PASS (com nota de triagem Android)
• Bug relacionado: Nenhum
• Resultado final: APROVADO (PASS)
