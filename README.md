# 🌱 Desafio QA: Cenários de Teste — Plantix

Repositório criado como entrega prática do **Módulo 2 · Aula 10 (Conclusão e Exercício)** do workshop **Base de Testes de Software** da [4ALL Tests]([[https://aprendendotestar.com.br](https://www.aprendendotestar.com.br/ia/aulas?aula=m2-a10)](https://www.aprendendotestar.com.br/ia/aulas?aula=m2-a10)).

## 📋 Objetivo do Desafio
Escolher um aplicativo real do setor do agronegócio disponível nas lojas de aplicativos, mapear suas funcionalidades principais a partir do site institucional e elaborar no mínimo **30 cenários de teste** (positivos e negativos), aplicando técnicas e tipos de testes de software.

---

## 📱 Aplicativo Analisado
* **Nome:** Plantix - seu médico agrícola (PEAT GmbH)
* **Site Institucional:** [Plantix Brasil](https://plantix.net/pt/)
* **Loja de Aplicativos:** [Google Play Store](https://play.google.com/store/apps/details?id=com.peat.GartenBank&hl=pt_BR)

### Funcionalidades Mapeadas
1. **Onboarding e Perfil do Produtor:** Configuração inicial, seleção de culturas de interesse e localização da propriedade.
2. **Diagnóstico por Foto:** Identificação de doenças, pragas e deficiências nutricionais via câmera ou galeria.
3. **Calculadora de Fertilizantes:** Cálculo de adubação (NPK) baseado na cultura selecionada e na área do lote.
4. **Biblioteca de Doenças e Dicas de Cultivo:** Pesquisa de sintomas, tratamentos químicos/biológicos e manejo preventivo.
5. **Previsão do Tempo e Alertas:** Consulta meteorológica agrícola e alertas fitossanitários regionais.
6. **Comunidade:** Criação de postagens, comentários e interação com especialistas agrícolas.

---

## 🛠️ Técnicas e Tipos de Teste Aplicados
* **Partição de Equivalência:** Validação de formatos de imagem suportados (`.jpg`, `.png` vs. `.pdf`, `.mp4`), campos de texto e buscas válidas/inválidas.
* **Análise de Valor Limite:** Valores mínimos, máximos, zero e negativos no campo numérico de tamanho de área da Calculadora de Fertilizantes.
* **Tabela de Decisão e Regras de Negócio:** Combinação de culturas, unidades de medida (hectares, alqueires, acres) e permissões de acesso à câmera/GPS.
* **Transição de Estados:** Comportamento do aplicativo ao alternar entre modo Online e Offline (Modo Avião) durante consultas e cadastros.
* **Testes Não Funcionais:** Usabilidade, Compatibilidade, Confiabilidade, Segurança e Desempenho.

---

## 📂 Estrutura do Repositório
* `README.md`: Documentação do desafio, levantamento funcional e técnicas aplicadas.
* `cenarios-de-teste.csv`: Planilha estruturada com os 30 cenários de teste executáveis no aplicativo móvel.

