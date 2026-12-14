
# Metodologia

**Trabalho:** Rebanhos, lavouras e mel: duas décadas de transformações na Serra da Capivara.

**Autor:** Pedro de Castro Ribeiro Neto.

**Disciplina:** Tópicos Especiais I — IFPI/SRN, 2026.2.

**Professor:** Alexandre Cajazeira.

**Página:** https://pedrocneto42.github.io/agropecuaria-serra-da-capivara/

## Pergunta e hipóteses

- **Pergunta:** O que o território produz mudou nas últimas duas décadas, e os municípios com mais agricultura familiar seguiram o mesmo caminho dos demais?

- **Hipótese 1:** O perfil produtivo dos municípios mudou ao longo das últimas duas décadas, com o crescimento da caprinocultura e da ovinocultura em relação à bovinocultura, o crescimento da apicultura e uma maior diversificação produtiva.

- **O que contrariaria a hipótese 1:** A ausência de crescimento dessas atividades ou a manutenção ou redução da diversificação produtiva.

- **Hipótese 2:** Os municípios com maior participação da agricultura familiar apresentaram maior diversificação produtiva ao longo das últimas duas décadas.

- **O que contrariaria a hipótese 2:** Os municípios com maior participação da agricultura familiar não apresentarem maior aumento da diversificação em comparação aos demais.

## Fontes

| Base | Órgão | Endereço | Data de obtenção |
|---|---|---|---|
| Pesquisa da Pecuária Municipal — Efetivo dos rebanhos | IBGE | https://sidra.ibge.gov.br/tabela/3939 | Dezembro de 2026 |
| Pesquisa da Pecuária Municipal — Produção de origem animal | IBGE | https://sidra.ibge.gov.br/tabela/74 | Dezembro de 2026 |
| Produção Agrícola Municipal | IBGE | https://sidra.ibge.gov.br/tabela/5457 | Dezembro de 2026 |
| Censo Agropecuário 2017 | IBGE | https://sidra.ibge.gov.br/tabela/6754 | Dezembro de 2026 |

## Checagem

- **O que é uma linha:** Na tabela histórica, cada linha representa um município em determinado ano. Na tabela de agricultura familiar, cada linha representa um município.

- **Cobertura:** 18 municípios estudados do território Serra da Capivara, no Piauí, entre 2005 e 2025, totalizando 21 anos e 378 registros de município e ano.

- **Agricultura familiar:** Dados referentes ao Censo Agropecuário de 2017.

- **Ausentes:** Foram identificados valores ausentes e símbolos especiais nas bases originais. Os valores correspondentes a zero foram diferenciados daqueles sem informação disponível.

- **Duplicidades:** Foram verificadas as combinações de código do município e ano, não sendo identificadas duplicidades nas tabelas finais.

- **Conferência com a fonte:** Foram comparados valores de São Raimundo Nonato com as tabelas originais do SIDRA/IBGE, incluindo informações de rebanhos, produção animal e lavouras.

- **Problemas encontrados:** As bases apresentavam diferentes estruturas, unidades de medida, cabeçalhos e símbolos para representar valores ausentes. Foram realizadas etapas de limpeza, padronização e integração utilizando Python e Pandas.

## Decisões

### Unidade de análise e recorte

A unidade de análise foi o município. Para a análise histórica, foram utilizadas observações anuais entre 2005 e 2025.

### Indicadores

**Participação da agricultura familiar:**

Número de estabelecimentos familiares dividido pelo total de estabelecimentos agropecuários, multiplicado por 100.

**Diversificação produtiva:**

Número de categorias produtivas presentes no município dividido pelo total de categorias selecionadas, multiplicado por 100.

Foram selecionadas 30 categorias:

- 21 categorias de lavouras;
- 6 categorias de rebanhos;
- 3 categorias de produtos de origem animal.

Para as lavouras, considerou-se a presença de área colhida positiva. Para os rebanhos e produtos de origem animal, foram considerados valores positivos.

O indicador mede a variedade das categorias selecionadas, não o volume produzido ou o equilíbrio entre as atividades.

**Variação percentual:**

((Valor final - Valor inicial) / Valor inicial) × 100.

**Variação em pontos percentuais:**

Percentual final menos percentual inicial.

### Medidas de localização e dispersão

Foram utilizadas média, mediana, desvio padrão e intervalo interquartil.

A escolha das medidas considerou a distribuição dos dados, a presença de valores atípicos e a necessidade de representar adequadamente os municípios.

A mediana e o intervalo interquartil foram priorizados em distribuições com assimetria ou valores extremos.

### Valores atípicos

Foi utilizado o critério de 1,5 vez o intervalo interquartil para identificar valores atípicos.

Foram identificadas sete ocorrências em cinco municípios:

- Caracol;
- Guaribas;
- São Raimundo Nonato;
- São João do Piauí;
- João Costa.

Esses registros foram mantidos nas tabelas. Foram realizadas comparações com e sem os valores atípicos para avaliar sua influência nos resultados.

### Escolha das visualizações

- Gráficos de linhas para representar a evolução dos rebanhos, da produção de mel e da diversificação produtiva.
- Gráfico de barras horizontais para comparar a participação da agricultura familiar entre os municípios.
- Gráfico de dispersão para analisar a relação entre agricultura familiar e variação da diversificação produtiva.

As visualizações foram elaboradas no Flourish, utilizando tabelas CSV produzidas no notebook.

A narrativa foi organizada em uma apresentação interativa do Flourish Story, incorporada à página HTML publicada no GitHub Pages.

## Resultados

### Hipótese 1 — Parcialmente corroborada

Entre 2005 e 2025:

- O rebanho caprino cresceu 82,74%.
- O rebanho ovino cresceu 35,64%.
- O rebanho bovino diminuiu 33,76%.
- A produção de mel cresceu 207,05%.
- A diversificação produtiva diminuiu de 50,56% para 37,41%.
- A quantidade média de categorias produtivas passou de 15,17 para 11,22 por município.

Os resultados corroboram a expectativa de mudança no perfil dos rebanhos e de crescimento da apicultura, mas contrariam a expectativa de aumento da diversificação produtiva.

### Hipótese 2 — Contrariada pelos resultados

A agricultura familiar representava 79,95% dos estabelecimentos agropecuários dos municípios estudados em 2017.

Todos os 18 municípios apresentaram redução da diversificação produtiva entre 2005 e 2025.

A correlação de Pearson entre a participação da agricultura familiar e a variação da diversificação foi de aproximadamente -0,247, indicando uma associação negativa fraca.

Ao retirar temporariamente João Costa da análise, a correlação passou para aproximadamente -0,042.

Portanto, não foi identificada a associação positiva esperada.

### O que os dados não permitem concluir

- Não é possível estabelecer relações de causa e efeito.
- Não é possível determinar as causas das mudanças nos rebanhos, na produção de mel ou nas lavouras.
- A participação da agricultura familiar tem como referência o ano de 2017, não representando necessariamente sua evolução durante todo o período.
- O indicador de diversificação representa apenas as categorias selecionadas.
- A presença de uma atividade produtiva não indica necessariamente sua importância econômica.

## Como refazer

1. Obtenha as bases de dados nos endereços apresentados na seção de fontes.
2. Abra o notebook disponibilizado neste repositório no Google Colab.
3. Ajuste os caminhos dos arquivos conforme o local de armazenamento das bases.
4. Execute as células na ordem apresentada.
5. Confira os resultados e as tabelas CSV utilizadas nas visualizações.

## Uso de IA

Foi utilizado o ChatGPT como ferramenta de apoio na compreensão dos conteúdos, elaboração e adaptação de códigos, tratamento dos dados, interpretação dos resultados, construção das visualizações e organização da narrativa.

As decisões metodológicas, a seleção dos dados e a responsabilidade pelo conteúdo final são do autor.
