# 📊 Relatório de Execução de Testes (Test Execution Report) — Plantix

Registro prático da execução dos 31 cenários de teste elaborados para o aplicativo **Plantix - seu médico agrícola**, como parte do estudo prático de Quality Assurance (4ALL Tests).

---

## 💻 Ambiente de Execução
* **Aplicativo:** Plantix - seu médico agrícola
* **Versão do App:** `5.9.0`
* **Dispositivo:** `Redmi Note 10 Pro Max`
* **Sistema Operacional:** `Android 13 TQK1.221013.002`
* **Tipo de Conexão:** Wi-Fi / Dados Móveis 4G / Modo Avião (Offline)
* **Data da Execução:** `07/12/2026`
* **Testador (QA):** Eduardo Araújo

---

## 📈 Resumo dos Resultados (Métricas)

| Status | Quantidade | Percentual |
| :--- | :---: | :---: |
| ✅ **Pass (Passou)** | `30` | `96,8%` |
| ❌ **Fail (Falhou)** | `1` | `3,2%` |
| ⚠️ **Blocked (Bloqueado)** | `0` | `0%` |
| ⏳ **Not Run (Não Executado)** | `30` | `0%` |
| **Total de Cenários** | **31** | **100%** |

---

## 📋 Registro Detalhado da Execução

| ID | Módulo | Cenário de Teste | Tipo | Status | ID do Bug | Observações / Evidências |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **CT-001** | Onboarding e Perfil | Configuração inicial com seleção de culturas válidas | Positivo | ✅ Pass | - | |
| **CT-002** | Onboarding e Perfil | Tentativa de avançar onboarding sem selecionar culturas | Negativo | ✅ Pass | - | O botão "Próximo" permance desabilitado.|
| **CT-003** | Onboarding e Perfil | Edição das culturas selecionadas no perfil do usuário | Positivo | ✅ Pass | - | |
| **CT-004** | Onboarding e Perfil | Negação de permissão de localização na configuração | Negativo | ✅ Pass | - | |
| **CT-005** | Diagnóstico por Foto | Diagnóstico via câmera com foto nítida de folha afetada | Positivo | ✅ Pass | - | Permissão concedida com "Apenas esta vez"; análise concluída com sucesso. |
| **CT-006** | Diagnóstico por Foto | Importação de imagem válida da galeria (`.jpg` ou `.png`) | Positivo | ✅ Pass | - | |
| **CT-007** | Diagnóstico por Foto | Tentativa de enviar arquivo com formato não suportado | Negativo | ✅ Pass | - | |
| **CT-008** | Diagnóstico por Foto | Envio de foto totalmente escura, desfocada ou sem planta | Negativo | ✅ Pass | - | |
| **CT-009** | Diagnóstico por Foto | Tentativa de usar câmera com permissão negada no sistema | Negativo | ✅ Pass | - | Comportamento nativo do Android validado: "Apenas esta vez" mantém a sessão ativa até o fechamento do app; negação validada após encerrar a sessão. |
| **CT-010** | Diagnóstico por Foto | Visualização de recomendações de tratamento pós-diagnóstico | Positivo | ✅ Pass | - | |
| **CT-011** | Calculadora Fertilizantes | Cálculo de NPK preenchendo cultura e área válida | Positivo | ✅ Pass | - | |
| **CT-012** | Calculadora Fertilizantes | Cálculo com valor decimal válido no limite mínimo (`0,1 ha`) | Positivo | ✅ Pass | - | |
| **CT-013** | Calculadora Fertilizantes | Tentativa de calcular informando área igual a zero (`0`) | Negativo | ✅ Pass | - | |
| **CT-014** | Calculadora Fertilizantes | Tentativa de inserir valor negativo ou letras no campo área | Negativo | ✅ Pass | - | |
| **CT-015** | Calculadora Fertilizantes | Conversão de unidade de medida de área (Hectare vs Acre) | Positivo | ✅ Pass | - | |
| **CT-016** | Calculadora Fertilizantes | Tentativa de calcular sem preencher o campo tamanho da área | Negativo | ✅ Pass Run | - | |
| **CT-017** | Biblioteca e Dicas | Busca por nome de praga ou doença existente na biblioteca | Positivo | ✅ Pass | - | |
| **CT-018** | Biblioteca e Dicas | Busca por termo inexistente ou caracteres especiais | Negativo | ⏳ Not Run | - | |
| **CT-019** | Biblioteca e Dicas | Filtro de doenças por fase de desenvolvimento da cultura | Positivo | ⏳ Not Run | - | |
| **CT-020** | Biblioteca e Dicas | Consulta de dicas de cultivo ao longo do ciclo agrícola | Positivo | ⏳ Not Run | - | |
| **CT-021** | Clima e Alertas | Consulta de previsão do tempo agrícola por localização | Positivo | ⏳ Not Run | - | |
| **CT-022** | Clima e Alertas | Verificação de recomendação de pulverização baseada no clima | Positivo | ⏳ Not Run | - | |
| **CT-023** | Clima e Alertas | Busca de cidade inexistente ao alterar localização manual | Negativo | ⏳ Not Run | - | |
| **CT-024** | Comunidade | Visualização de postagens e respostas de especialistas | Positivo | ⏳ Not Run | - | |
| **CT-025** | Comunidade | Criação de nova postagem com pergunta e foto na comunidade | Positivo | ⏳ Not Run | - | |
| **CT-026** | Comunidade | Tentativa de publicar na comunidade sem preencher descrição | Negativo | ⏳ Not Run | - | |
| **CT-027** | Offline e Desempenho | Abertura do app e consulta de histórico em Modo Offline | Positivo | ⏳ Not Run | - | |
| **CT-028** | Offline e Desempenho | Tentativa de realizar novo diagnóstico por foto sem internet | Negativo | ⏳ Not Run | - | |
| **CT-029** | Offline e Desempenho | Restabelecimento de conexão após tentativa de uso offline | Positivo | ⏳ Not Run | - | |
| **CT-030** | Offline e Desempenho | Tempo de resposta da análise de imagem em rede 4G | Positivo | ⏳ Not Run | - | |
| **CT-031** | Autenticação e Cadastro | Cadastro de novo usuário via número de telefone (SMS) | Positivo | ❌ Fail | `BUG-001` | Exibe erro inesperado inicialmente; após nova tentativa exibe confirmação de envio, mas o SMS não chega após > 30 min. |

---

## 🚦 Legenda de Status
* ✅ **Pass:** O comportamento real correspondeu exatamente ao resultado esperado.
* ❌ **Fail:** O sistema apresentou comportamento divergente ou erro (gerar Bug Report vinculado).
* ⚠️ **Blocked:** Não foi possível executar o teste devido a impedimento externo (ex.: servidor fora do ar, falta de massa de dados).
* ⏳ **Not Run:** Cenário aguardando execução.
