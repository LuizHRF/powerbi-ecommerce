# Projeto de Business Intelligence - E-commerce Brasileiro

Este projeto foi desenvolvido como trabalho final da disciplina de
**Tópicos Especiais em Computação XX - Business Intelligence** da
Universidade Federal da Fronteira Sul (UFFS).

O objetivo foi aplicar conceitos de **Business Intelligence** em um
dataset público, utilizando o **Power BI** para
modelagem, análise e visualização de dados.

ALterativamente, o dashboard completo pode ser acessado [neste
link](https://drive.google.com/drive/folders/1P6Mmw_4tbPv7lEd0aVKq5i6cVjCzSE_T?usp=sharing).

------------------------------------------------------------------------

##  Objetivos do Projeto

Explorar dados de vendas online no Brasil e responder a questões de
negócio, tais como:

1.  **Vendas por Produto e Categoria** -- identificar os mais vendidos e
    os que mais geram receita.\
2.  **Métodos de Pagamento** -- analisar popularidade e valores médios
    por tipo de pagamento.\
3.  **Precisão das Entregas** -- verificar diferenças entre prazo
    estimado e real.\
4.  **Satisfação dos Clientes** -- avaliar notas e comentários deixados
    após as compras.\
5.  **Comportamento de Clientes** -- identificar padrões de compra.\
6.  **Performance dos Vendedores** -- comparar volumes de vendas por
    vendedor.\
7.  **Análise Geográfica** -- mapear demanda em diferentes regiões.\
8.  **Preço Médio por Categoria** -- entender a precificação por
    produto/categoria.\
9.  **Pedidos Cancelados** -- analisar perfil e frequência de
    cancelamentos.

------------------------------------------------------------------------

## Imagens do Projeto

Algumas imagens da versão final do projeto:

- Visão geral das vendas por categoria
![Alt text](/img/img1.png "Tela Inicial")

- Distribuição geográfica das vendas
![Alt text](/img/img2.png "Geografia")

- Satisfação dos clientes
![Alt text](/img/img3.png "Satisfação")

------------------------------------------------------------------------

##  Dataset Utilizado

O dataset utilizado é o **Brazilian E-Commerce Public Dataset by
Olist**, disponível no
[Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

Ele contém múltiplas tabelas relacionadas, incluindo: 
- **Pedidos (Orders)** -- status, datas, estimativas de entrega.\
- **Clientes (Customers)** -- localização e perfil.\
- **Produtos (Products)** -- categorias, dimensões, imagens.\
- **Vendedores (Sellers)** -- localização e logística.\
- **Pagamentos (Payments)** -- métodos, valores, parcelas.\
- **Avaliações (Reviews)** -- notas e comentários dos clientes.\
- **Geolocalização** -- CEP, latitude e longitude (não utilizada no
modelo final).

------------------------------------------------------------------------

##  Modelagem de Dados

Foi adotado um **Modelo Estrela (Star Schema)** para otimizar as
análises.\
Principais transformações: - Criação da tabela **dCalendário** para
análises temporais.\
- Criação da tabela **Parcelamentos** para detalhar pagamentos.\
- Criação da tabela **dOrderItems** (junção de pedidos e produtos).\
- Criação da tabela **Medidas** (repositório de cálculos).\
- Exclusão da tabela de geolocalização devido a inconsistências.\
- Normalização de colunas de datas/horas e ajuste de categorias
ausentes.

------------------------------------------------------------------------

##  Orgaização do Projeto

- `ProjetoFinal.pdf`: Pdf com descrição mais detalhada do projeto, icluido métricas e afins
- `BI.7z`: Projeto **PowerBI** compactado
- `/img`: Imagens do projeto


------------------------------------------------------------------------

**Autor: Luiz Henrique Rigo Faccio**
