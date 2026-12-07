# BR-001: Falha intermitente e não recebimento de código SMS no cadastro

## 1. Identificação do defeito
* **ID:** BUG-001
* **Título:** Erro inesperado seguido de falso positivo no envio de código SMS (código não recebido após > 30 min)
* **Módulo:** Autenticação / Cadastro de Usuário
- **Caso de teste relacionado:** CT-031
- **Ambiente:** Aplicativo mobile
* **Severidade:** Alta (Bloqueia a criação de conta via número de telefone)
* **Prioridade:** Alta (Impede a entrada de novos usuários que optam pelo cadastro via SMS)
- **Tipo:** Defeito funcional
* **Status:** Aberto

---

## 💻 Ambiente de Teste
* **Aplicativo:** Plantix - seu médico agrícola
* **Versão do App:** 5.9.0
* **Dispositivo:** Smartphone Android
* **Sistema Operacional:** Android 13 TQK1.221013.002
* **Conexão:** Wi-Fi ou Dados Móveis 4G ativos (sinal de rede celular ativo para recebimento de SMS)

---

## 📝 Descrição do Problema
Ao tentar realizar o cadastro via número de telefone na tela **"Junte-se ao Plantix"**, o sistema apresenta comportamento intermitente e falha na entrega do código OTP:
1. Inicialmente, ao tocar em **"Enviar código de verificação"**, o app exibe um alerta genérico de erro (*"Ocorreu um erro inesperado. Tente novamente!"*).
2. Em uma tentativa subsequente, o app muda o comportamento e exibe a mensagem de confirmação **"Seu código de verificação foi enviado para +553799XXXXXXX."**, porém o SMS **nunca chega** ao dispositivo, mesmo após aguardar mais de **30 minutos**.

### Testes de Isolamento Realizados
* **Caracteres especiais e tamanho do nome:** Testado com nome completo acentuado e com nome simples sem acentos (`Eduardo Araujo`). O erro persistiu.
* **Formatação / DDI:** Confirmado que não há seletor de país (DDI) na tela; o número foi inserido no padrão internacional E.164 (`+55` + DDD + número).
* **Recebimento de rede:** Verificado que o dispositivo possui sinal de operadora ativo e recebe SMS de outros serviços normalmente, descartando bloqueio local do aparelho.

---

## 🔄 Passos para Reproduzir
1. Abrir o aplicativo **Plantix**, clicar no ícone **Você**, clicar no botão **Entrar**, na tela **"Junte-se ao Plantix"** clicar em **Cadastrar-se com número ...**.
2. No campo **"Insira seu nome"**, preencher um nome válido (ex.: `Usuario Teste QA`).
3. No campo **"Insira seu número de telefone"**, inserir um número de celular brasileiro válido com DDI (ex.: `+5537999999999`).
4. Tocar no botão **"Enviar código de verificação"** (observar a exibição do erro *"Ocorreu um erro inesperado. Tente novamente!"*).
5. Tocar novamente no botão **"Enviar código de verificação"**.
6. Observar a mensagem de sucesso (*"Seu código de verificação foi enviado para..."*) e aguardar o recebimento do SMS.

---

## 🎯 Resultado Esperado
O sistema deve processar a requisição de forma consistente na primeira tentativa, disparar o SMS através do gateway de mensagens e entregar o código de verificação (OTP) ao usuário dentro de alguns segundos (tempo padrão de expiração de OTP).

---

## ❌ Resultado Atual
1. Nas primeiras tentativas, o sistema retorna **"Ocorreu um erro inesperado. Tente novamente!"**.
2. Quando o sistema finalmente exibe a confirmação de envio (*"Seu código de verificação foi enviado para +553799XXXXXXX."*), ocorre uma **falha silenciosa** na entrega: o código SMS não é recebido mesmo após **30 minutos** de espera, impossibilitando concluir o cadastro.

---

## 🔍 Análise Técnica / Hipóteses (Visão de QA)
* **Falso positivo na API de autenticação:** O front-end exibe sucesso assim que recebe resposta `200 OK` da requisição inicial, mas o provedor de gateway SMS (ex.: Firebase Auth / Twilio) pode estar falhando no roteamento internacional para operadoras brasileiras (DDD 37) ou bloqueando por *rate limit* devido às tentativas anteriores.
* **Inconsistências adicionais de UI/UX identificadas:** Ausência de seletor automático de DDI (`+55`) e exibição redundante do link *"Novo no Plantix? Cadastrar-se"* dentro da própria tela de cadastro.

---

## 📎 Evidências
* `evidencias/bug001_01_erro_inesperado.png` *(Print do Snackbar "Ocorreu um erro inesperado. Tente novamente!")*
* `evidencias/bug001_02_confirmacao_envio_sem_sms.png` *(Print da mensagem "Seu código de verificação foi enviado para..." com horário da barra de status comprovando a espera > 30 min — dados pessoais anonimizados)*
