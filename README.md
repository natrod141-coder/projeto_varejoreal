# Análise de Cestas de Compras: Comparativo de Algoritmos de Associação

Este repositório contém um pipeline de Ciência de Dados focado na mineração de Regras de Associação aplicado a um conjunto de dados do varejo brasileiro. O objetivo principal do projeto foi identificar padrões de consumo ocultos nas transações dos clientes e avaliar o desempenho computacional das três principais abordagens matemáticas do mercado: Apriori, FP-Growth e ECLAT.

## Objetivo do Projeto

Descobrir quais produtos são frequentemente comprados juntos para embasar decisões estratégicas de negócio, tais como:
* Reorganização do layout da loja física.
* Criação de promoções cruzadas e combos de produtos.
* Otimização do gerenciamento de estoque baseada em demanda associada.

Para garantir a relevância estatística das descobertas, o projeto utilizou três métricas fundamentais: Suporte, Confiança e Lift.

## Metodologia e Preparação dos Dados

Os dados brutos consistiam em um registro transacional longo. A etapa de pré-processamento exigiu as seguintes transformações:
1. Agrupamento de itens por ID de transação.
2. Aplicação de One-Hot Encoding via `TransactionEncoder` para criar uma matriz esparsa necessária para os algoritmos horizontais.
3. Criação de listas verticais para alimentar o algoritmo baseado em interseção de conjuntos.

Os parâmetros rigorosos definidos para a filtragem final foram:
* **Suporte Mínimo:** 2% (0.02)
* **Confiança Mínima:** 30% (0.30)
* **Lift Mínimo:** 1.2

## Algoritmos Avaliados

O pipeline executou e comparou três algoritmos distintos para resolver o mesmo problema matemático:

1. **Apriori:** O algoritmo clássico da mineração de dados. Ele realiza múltiplas varreduras horizontais na base de dados para construir os conjuntos frequentes passo a passo. Por exigir muitas leituras do disco e da memória, serve como nossa linha de base para tempo de execução.
2. **FP-Growth (Frequent Pattern Growth):** Uma evolução moderna que lê a base de dados apenas duas vezes para construir uma estrutura de árvore compacta em memória. Ao evitar a geração de candidatos intermediários, ele promete ser substancialmente mais rápido.
3. **ECLAT (Equivalence Class Transformation):** Uma abordagem diferente que analisa a base de dados verticalmente. Em vez de perguntar quais itens estão em uma transação, ele mapeia em quais transações um item aparece e realiza interseções matemáticas para encontrar combinações.

## Resultados e Insights

### 1. Desempenho Computacional
O teste de estresse provou a superioridade arquitetônica do FP-Growth para bases de varejo, especialmente quando o suporte mínimo é reduzido para encontrar regras de nicho.

* **FP-Growth:** ~0.14 segundos. Extremamente eficiente e estável.
* **Apriori:** ~0.24 segundos.
* **ECLAT:** ~150.8 segundos. O algoritmo sofreu penalidades graves de desempenho devido à necessidade de calcular loops iterativos puros em Python para gerar as regras a partir de suportes baixos, evidenciando que abordagens verticais não otimizadas em C podem gerar gargalos críticos.

![Painel Comparativo de Desempenho dos Algoritmos](meu_painel_comparativo.png)

### 2. Validação Matemática
Apesar da disparidade no tempo de execução, os três algoritmos provaram consistência estatística. Tanto o FP-Growth quanto o Apriori descobriram exatamente as mesmas 24 regras de ouro. O ECLAT encontrou 23 regras devido a um limite de combinações configurado para evitar travamento da máquina.

### 3. Aplicação em Negócios (Padrões Encontrados)
A maioria das associações descobertas apresentou um *Lift* concentrado entre 2 e 6, indicando conexões de consumo fortíssimas. Algumas das regras de maior destaque prático incluem:
* **Associação de Panificação:** O combo "Farinha de Trigo -> Fermento em Pó" apresentou Lift superior a 6, indicando intenção clara de preparo caseiro.
* **Cesta de Fim de Semana:** Combinações como "Uva -> Vinho Tinto/Rosé" e "Refrigerante + Salgadinho -> Cerveja" revelaram padrões comportamentais de lazer.
* **Café da Manhã Completo:** Forte atração mútua entre Pão de Forma, Presunto e Requeijão.

## Exportação de Resultados
O pipeline não se encerra apenas em gráficos visuais e análises em tela. Para conectar os achados com a equipe de negócios, o script limpa automaticamente a formatação técnica das listas e exporta um arquivo `.csv` codificado adequadamente para softwares de planilha como o Excel, garantindo aplicabilidade imediata das regras na tomada de decisão gerencial.

## Tecnologias Utilizadas
- **Python** (Pandas)
- **Mineração de padrões:** MLxtend (Apriori, FP-Growth) e pyECLAT
- **Visualização:** Matplotlib, Seaborn

## Como Reproduzir
1. Coloque o dataset `varejo_brasil_long.csv` na raiz do projeto (arquivos de dados brutos são ignorados pelo Git).
2. Instale as dependências: `pip install pandas matplotlib seaborn mlxtend pyECLAT jupyter`.
3. Execute o notebook `pipeline.ipynb`. As regras finais são exportadas em `regras_associacao_varejo.csv`.
