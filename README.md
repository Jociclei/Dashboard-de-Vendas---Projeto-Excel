# 📊 Dashboard de Vendas - Excel

## 📋 Descrição do Projeto

Dashboard interativo de vendas desenvolvido em Excel, com foco na organização e visualização de dados. O projeto transforma dados brutos de vendas em informações visuais claras e úteis, permitindo análise eficaz de desempenho e tomada de decisões baseadas em dados.

## 🎯 Objetivo

Criar um dashboard profissional que permita:
- Visualizar métricas-chave de vendas (KPIs)
- Analisar performance por vendedor, região e categoria
- Acompanhar evolução mensal de vendas
- Identificar produtos mais vendidos
- Calcular ticket médio e descontos aplicados

## 📂 Estrutura do Arquivo

O arquivo `dashboard_vendas.xlsx` contém 3 planilhas:

### 1️⃣ **Dados** - Base de Dados Bruta
- 150 registros de vendas simulados
- Período: Janeiro a Dezembro de 2024
- **Colunas:**
  - Data da venda
  - Vendedor (5 vendedores)
  - Região (Norte, Sul, Leste, Oeste, Centro)
  - Produto (7 produtos diferentes)
  - Categoria (Hardware, Periféricos, Áudio, Vídeo, Acessórios)
  - Quantidade vendida
  - Preço unitário
  - Total (fórmula: Quantidade × Preço)
  - Desconto %
  - Valor Final (fórmula: Total × (1 - Desconto%))

### 2️⃣ **Resumo** - Dashboard Principal
Contém os principais indicadores e visualizações:

**KPIs Principais:**
- 💰 Total de Vendas
- 📦 Número de Transações
- 🎯 Ticket Médio
- 🏷️ Desconto Médio
- 🏆 Melhor Vendedor

**Análises Detalhadas:**
- 👥 **Vendas por Vendedor** - Tabela e gráfico de barras
- 🗺️ **Vendas por Região** - Tabela e gráfico de pizza
- 📊 **Vendas por Categoria** - Tabela com percentual e gráfico
- 🌟 **Top 5 Produtos** - Ranking dos mais vendidos

### 3️⃣ **Análise Mensal** - Evolução Temporal
- Vendas mensais de Janeiro a Dezembro
- Número de transações por mês
- Ticket médio mensal
- Crescimento percentual mês a mês
- Gráfico de linha mostrando evolução

## 🔧 Recursos Técnicos

### Fórmulas Utilizadas
- `SUM()` - Somatórios de vendas
- `SUMIF()` - Vendas por critério (vendedor, região, categoria)
- `SUMIFS()` - Vendas por múltiplos critérios (análise mensal)
- `AVERAGE()` - Cálculo de médias
- `COUNTA()` - Contagem de transações
- `INDEX/MATCH` - Identificação do melhor vendedor
- `DATE()` - Manipulação de datas para análise mensal

### Formatações Aplicadas
- ✅ Formatação condicional de números (moeda brasileira)
- ✅ Formatação de datas (DD/MM/YYYY)
- ✅ Formatação de percentuais
- ✅ Cores profissionais e consistentes
- ✅ Cabeçalhos destacados
- ✅ Largura de colunas otimizada

### Gráficos Incluídos
1. 📊 Gráfico de Barras - Vendas por Vendedor
2. 🥧 Gráfico de Pizza - Participação por Região
3. 📊 Gráfico de Barras - Vendas por Categoria
4. 📈 Gráfico de Linha - Evolução Mensal

## 📊 Dados Utilizados

Os dados são **simulados** e incluem:

**Vendedores:**
- Ana Silva
- Carlos Souza
- Marina Costa
- Pedro Santos
- Julia Lima

**Regiões:**
- Norte
- Sul
- Leste
- Oeste
- Centro

**Produtos:**
- Notebook (R$ 2.500,00)
- Mouse (R$ 45,00)
- Teclado (R$ 120,00)
- Monitor (R$ 800,00)
- Headset (R$ 150,00)
- Webcam (R$ 200,00)
- Hub USB (R$ 80,00)

**Período de Análise:** Janeiro a Dezembro de 2024

## 🚀 Como Usar

1. **Abra o arquivo:** `dashboard_vendas.xlsx`
2. **Navegue pelas planilhas:**
   - Comece pelo **Resumo** para visão geral
   - Consulte **Dados** para informações detalhadas
   - Analise **Análise Mensal** para tendências temporais
3. **Interaja com os dados:**
   - Todos os gráficos são interativos
   - Todas as fórmulas são dinâmicas
   - Você pode adicionar novos dados na planilha "Dados" e o dashboard será atualizado automaticamente

## 🔄 Como Adicionar Novos Dados

Para adicionar novas vendas:
1. Vá para a planilha **Dados**
2. Adicione uma nova linha com as informações
3. As fórmulas nas colunas "Total" e "Valor Final" são automaticamente aplicadas
4. O dashboard será atualizado automaticamente

## 📈 Métricas de Exemplo

Com base nos dados simulados, você encontrará:
- Total de vendas superior a R$ 200.000
- Ticket médio variando entre R$ 1.000 - R$ 2.000
- Descontos médios entre 5-10%
- Performance variada entre vendedores
- Distribuição equilibrada entre regiões

## 💡 Possíveis Melhorias Futuras

- [ ] Adicionar filtros dinâmicos (tabelas dinâmicas)
- [ ] Incluir metas de vendas e comparação com realizado
- [ ] Adicionar análise de sazonalidade
- [ ] Criar projeções para próximos meses
- [ ] Incluir análise de margem de lucro
- [ ] Adicionar dashboards por vendedor individual

## 🛠️ Tecnologias Utilizadas

- **Microsoft Excel / LibreOffice Calc**
- **Python (openpyxl)** - Para geração automatizada do dashboard
- **Fórmulas Excel** - Para cálculos dinâmicos
- **Gráficos Excel** - Para visualizações

## 📝 Autor

Dashboard desenvolvido como projeto de análise de dados e visualização.

## 📄 Licença

Este projeto é livre para uso educacional e comercial.

---

## 🎓 Aprendizados

Este projeto demonstra:
- ✅ Organização eficiente de dados
- ✅ Uso de fórmulas avançadas do Excel
- ✅ Criação de dashboards profissionais
- ✅ Visualização de dados com gráficos
- ✅ Análise de performance de vendas
- ✅ Boas práticas em formatação de planilhas

---

**Desenvolvido com 💙 para aprendizado e análise de dados**
