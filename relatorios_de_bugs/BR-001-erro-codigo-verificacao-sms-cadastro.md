# 🐞 Bug Report: Erro inesperado ao solicitar código de verificação SMS no cadastro

## 📌 Informações Gerais
* **ID do Bug:** `BUG-001`
* **Título:** Mensagem "Ocorreu um erro inesperado. Tente novamente!" ao solicitar código SMS no cadastro por telefone
* **Módulo:** Autenticação / Cadastro de Usuário
* **Severidade:** Alta (Bloqueia a criação de conta via número de telefone)
* **Prioridade:** Alta (Impede a entrada de novos usuários que optam pelo cadastro via SMS)
* **Status:** Aberto

---

## 💻 Ambiente de Teste
* **Aplicativo:** Plantix - seu médico agrícola
* **Versão do App:** `X.XX.X` *(Preencher com a versão instalada na Play Store)*
* **Dispositivo:** Smartphone Android
* **Sistema Operacional:** Android
* **Conexão:** Wi-Fi / Dados Móveis 4G ativos

---

## 📝 Descrição do Problema
Na tela **"Junte-se ao Plantix"**, ao preencher o nome e um número de celular válido no formato internacional (`+55` + DDD + número) e acionar o botão **"Enviar código de verificação"**, o aplicativo exibe imediatamente um *Snackbar* no rodapé com a mensagem **"Ocorreu um erro inesperado. Tente novamente!"**.

### Testes de Isolamento Realizados
* **Teste de caracteres especiais / tamanho:** Testado com nome completo acentuado e também com nome simples sem acentos (`Eduardo Araujo`). O erro persistiu em ambos os casos.
* **Verificação de formatação / DDI:** Confirmado que a tela não possui seletor automático de código de país (DDI), exigindo a digitação manual do `+55`. Mesmo com o formato E.164 (`+553799XXXXXXX`), a requisição falha.

---

## 🔄 Passos para Reproduzir
1. Abrir o aplicativo **Plantix** e acessar a opção de cadastro com número de telefone (**"Junte-se ao Plantix"**).
2. No campo **"Insira seu nome"**, digitar um nome válido (ex.: `Usuario Teste QA`).
3. No campo **"Insira seu número de telefone"**, digitar um número válido com DDI do Brasil (ex.: `+5537999999999`).
4. Tocar no botão azul **"Enviar código de verificação"**.

---

## 🎯 Resultado Esperado
O sistema deve validar os dados informados, disparar o SMS com o código de verificação (OTP) para o número de telefone e redirecionar o usuário para a tela de confirmação do código.

---

## ❌ Resultado Atual
O aplicativo exibe o alerta **"Ocorreu um erro inesperado. Tente novamente!"** na parte inferior da tela e permanece bloqueado na mesma etapa, mesmo após múltiplas tentativas.

---

## 💡 Observações Adicionais de UI/UX
* O campo de telefone não possui seletor de país (DDI) nem máscara de formatação, o que pode induzir usuários leigos a digitarem o número sem o `+55`.
* Na mesma tela de cadastro (*"Junte-se ao Plantix"*), é exibido o link *"Novo no Plantix? Cadastrar-se"*, gerando redundância visual com a tela de login.

---

## 📎 Evidências
* `evidencias/bug001_erro_envio_codigo_sms.png` *(Print da tela com dados pessoais anonimizados)*
