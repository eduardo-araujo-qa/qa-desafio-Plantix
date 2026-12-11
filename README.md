# 🌱 Desafio QA: Cenários de Teste — Plantix

Repositório criado como entrega prática do **Módulo 2 · Aula 10 (Conclusão e Exercício)** do workshop **Base de Testes de Software** da [4ALL Tests](https://aprendendotestar.com.br/ia/aulas?aula=m2-a10).
Com levantamento funcional, 31 cenários de teste (19 positivos e 12 negativos) e execução real em Android.


## 📋 Objetivo do Desafio
Escolher um aplicativo real do setor do agronegócio disponível nas lojas de aplicativos, mapear suas funcionalidades principais a partir do site institucional e elaborar no mínimo **31 cenários de teste** (positivos e negativos), aplicando técnicas e tipos de testes de software.

## Destaque da Execução

Durante o teste de cadastro por telefone (CT-031), foi identificado um defeito real (BR-001): o app exibiu "Ocorreu um erro inesperado. Tente novamente!" nas primeiras tentativas e, depois, confirmou o envio do código sem entregar o SMS após mais de 30 minutos.

---

## 📱 Aplicativo Analisado
- **Nome:** Plantix - seu médico agrícola (PEAT GmbH)
- **Site Institucional:** [Plantix Brasil](https://plantix.net/pt/)
- **Loja de Aplicativos:** [Google Play Store](https://play.google.com/store/apps/details?id=com.peat.GartenBank&hl=pt_BR)

### Funcionalidades Mapeadas
1. **Onboarding e Perfil:** Configuração inicial, seleção de culturas de interesse, edição de perfil e permissões de localização.
2. **Diagnóstico por Foto:** Identificação de doenças, pragas e deficiências nutricionais via câmera ou galeria, além da visualização de recomendações de tratamento.
3. **Calculadora de Fertilizantes:** Cálculo de adubação (NPK) baseado na cultura selecionada, tamanho da área, limites numéricos e conversão de unidades.
4. **Biblioteca e Dicas:** Pesquisa de pragas e doenças, filtros por fase de desenvolvimento e consulta de dicas de cultivo ao longo do ciclo agrícola.
5. **Clima e Alertas:** Consulta meteorológica agrícola por localização, verificação de condições para pulverização e validação de busca de cidade.
6. **Comunidade:** Visualização de postagens e respostas de especialistas, criação de perguntas com foto e validação de campos obrigatórios.
7. **Offline e Desempenho:** Abertura do aplicativo e acesso ao histórico em Modo Avião, tratamento de ausência de rede, restabelecimento de conexão e tempo de resposta em rede móvel.

---

## 🛠️ Técnicas e Tipos de Teste Aplicados
- **Partição de Equivalência:** Validação de formatos de imagem suportados (`.jpg`, `.png` vs. `.pdf`, `.mp4`), campos de texto, seleções válidas/inválidas e buscas.
- **Análise de Valor Limite:** Valores decimais no limite mínimo (`0,1 ha`), zero (`0`), valores negativos e campos em branco na Calculadora de Fertilizantes.
- **Tabela de Decisão e Regras de Negócio:** Combinação de culturas, unidades de medida (hectares vs. acres), estágios de desenvolvimento e condições climáticas para pulverização.
- **Transição de Estados:** Comportamento do aplicativo ao alternar entre modo Online e Offline (Modo Avião) e ao restabelecer a conexão.
- **Testes Não Funcionais:** Usabilidade, Compatibilidade, Confiabilidade, Segurança e Desempenho.

---

## Corte Atual da Execução

| Status | Quantidade | Percentual |
| :--- | :---: | :---: |
| ✅ **Pass (Passou)** | `30` | `96,8%` |
| ❌ **Fail (Falhou)** | `1` | `3,2%` |
| ⚠️ **Blocked (Bloqueado)** | `0` | `0%` |
| ⏳ **Not Run (Não Executado)** | `0` | `0%` |
| **Total de Cenários** | **31** | **100%** |

## 📂 Estrutura do Repositório
- `README.md`: Documentação do desafio, levantamento funcional, técnicas aplicadas e visão geral dos artefatos de teste.
- `cenarios-de-teste.csv`: Arquivo tabular com os **31 cenários de teste executáveis** (19 positivos e 12 negativos) em **8 colunas** (`ID`, `Modulo`, `Cenario`, `Tipo`, `Tecnica_ou_Tipo_Teste`, `Pre_Condicao`, `Passos` e `Resultado_Esperado`), formatado com vírgulas e aspas para renderizar como tabela no GitHub e facilitar importações.
- `cenarios-de-teste-plantix.xlsx`: Planilha estruturada para execução e acompanhamento de QA, contendo:
- `Cenarios_de_Teste`: os 31 cenários com passos quebrados por linha dentro da célula, cabeçalho congelado, filtros ativos e colunas adicionais `Status_Execucao` (com lista suspensa e formatação condicional) e `Observacoes`.
- `Resumo_Dashboard`: indicadores dinâmicos de cobertura, distribuição por módulo, acompanhamento de status de execução e gráfico comparativo de cenários positivos vs. negativos.
- `execucao-de-testes.md`: Acompanhamento tabular da rodada com status, vínculo de defeitos e observações de campo.
- `casos-de-teste/CT-009-tentativa-de-usar-camera-com-permissao-negada-no-sistema.md`: Registro detalhado da validação de permissão de câmera no Android (PASS, sem abertura de bug).
- `casos-de-teste/CT-031-Cadastro-novo-usuário-via-número-telefone-SMS.md`: Especificação detalhada do cadastro por telefone (FAIL), com espaço pronto para reteste.
- `relatorios_de_bugs/BR-001-erro-codigo-verificacao-sms-cadastro.md`: Relato reproduzível do defeito BR-001, incluindo testes de isolamento e notas de UI/UX.
- `evidencias/`: Capturas da execução (bug001_01_erro_inesperado.jpeg e bug001_02_confirmacao_envio_sem_sms.jpeg).
