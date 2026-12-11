# CT-031 — Cadastro de novo usuário via número de telefone (SMS)

## 1. Identificação

- **ID:** CT-031
- **Título:** Cadastro de novo usuário via número de telefone (SMS)
- **Módulo:** Autenticação e Cadastro
- **Tipo de teste:** Funcional (Positivo) / Partição de Equivalência
- **Abordagem:** Teste manual
- **Origem:** Desafio prático de QA — Workshop Base de Testes de Software (4ALL Tests)
- **Status final:** REPROVADO (FAIL — Aguardando correção do BR-001)

## 2. Objetivo

Verificar se o sistema permite o cadastro de um novo usuário por meio de um número de telefone válido no padrão internacional, enviando o código de verificação (OTP) via SMS e avançando para a etapa de validação.

## 3. Pré-condição

- O aplicativo **Plantix** deve estar instalado no dispositivo móvel.
- O dispositivo deve possuir conexão ativa com a internet (Wi-Fi ou dados móveis) e sinal de rede celular ativo para recebimento de SMS.
- A tela de cadastro por telefone (**"Junte-se ao Plantix"**) deve estar acessível.

## 4. Dados de teste

- **Campo "Insira seu nome":** Nome válido (ex.: `Usuario Teste QA` / testado com e sem acentuação).
- **Campo "Insira seu número de telefone":** Número de celular brasileiro válido no formato internacional E.164 (ex.: `+5537999999999`).

## 5. Passos para execução

1. Abrir o aplicativo **Plantix** e acessar a opção **"Cadastre-se com número [ícone de telefone]"** (tela *"Junte-se ao Plantix"*).
2. No campo **"Insira seu nome"**, preencher com um nome válido.
3. No campo **"Insira seu número de telefone"**, inserir um número de celular válido contendo o DDI (`+55`), DDD e número.
4. Acionar o botão **"Enviar código de verificação"**.
5. Verificar o comportamento apresentado pelo sistema e aguardar o recebimento do código SMS no dispositivo.

## 6. Resultado esperado

O sistema deve validar os dados informados, disparar o SMS com o código de verificação (OTP) para o número de telefone cadastrado dentro de alguns segundos e avançar para a tela de inserção do código.

## 7. Resultado obtido

Na execução real no aplicativo **Plantix**, o sistema apresentou comportamento intermitente seguido de falha na entrega do código:
1. Nas primeiras tentativas ao acionar **"Enviar código de verificação"**, o aplicativo exibiu o alerta genérico: *"Ocorreu um erro inesperado. Tente novamente!"*.
2. Após nova tentativa, o aplicativo exibiu a mensagem de confirmação: *"Seu código de verificação foi enviado para +553799XXXXXXX."*, porém o código SMS não foi recebido no dispositivo mesmo após um tempo de espera superior a **30 minutos**.

## 8. Resultado da execução

**Status: REPROVADO (FAIL)**

O comportamento apresentado não correspondeu ao resultado esperado, pois houve falha intermitente na requisição e não entrega do código de verificação por SMS, impedindo a conclusão do cadastro.

## 9. Reteste após correção (quando aplicável)

**Resultado obtido no reteste:**

*Pendente — Aguardando correção da equipe de desenvolvimento referente ao `BR-001`.*

**Status do reteste: PENDENTE (NOT RUN)**

## 10. Conclusão

O caso de teste foi reprovado durante a execução prática no aplicativo **Plantix**, evidenciando falha na integração do serviço de envio de SMS (OTP) e bloqueando o fluxo de cadastro via telefone.

**Histórico de execução:**

- Execução inicial: FAIL
- Defeito relacionado: BR-001
- Reteste após correção: Pendente
- Resultado final: REPROVADO (FAIL)
