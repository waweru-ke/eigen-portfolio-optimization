# Portfolio Management: Finding an Eigen Portfolio

An exploration of **Principal Component Analysis (PCA) in quantitative portfolio management**, investigating how dimensionality reduction can be used to identify dominant sources of variation in stock returns and construct eigenportfolios.

The project applies PCA to a cross-section of stock returns, examines the resulting principal components, and evaluates portfolios constructed from their associated weights using risk-adjusted performance measures.

## Overview

Financial markets contain large numbers of assets whose returns are often correlated. Managing portfolios across such assets can introduce challenges related to dimensionality, redundancy, and risk diversification.

This project explores how PCA can address some of these challenges by transforming correlated stock returns into a smaller set of uncorrelated principal components.

These components are subsequently used to construct **eigenportfolios**, which are evaluated using the Sharpe ratio and tested against an equally weighted benchmark.

The overall objective is to investigate whether dimensionality reduction can provide useful insights for portfolio construction and investment performance.

## What I Explored

- Exploratory data analysis of stock prices and returns
- Correlation analysis across financial assets
- Data preprocessing, missing-value handling, and outlier treatment
- Standardization of stock returns
- Principal Component Analysis (PCA)
- Explained variance and cumulative explained variance
- Construction and interpretation of eigenportfolios
- Portfolio weighting and Sharpe ratio optimization
- Out-of-sample portfolio backtesting
- Comparison against an equally weighted portfolio

## Key Findings

The PCA analysis revealed substantial common variation across the stocks, with the first principal component explaining approximately **40% of the total variation in daily returns**.

The cumulative explained variance analysis indicated that approximately ten principal components captured around **73% of the variation** in the dataset.

The project also explored how different eigenportfolios performed relative to an equally weighted benchmark. The out-of-sample comparisons showed that performance varied considerably across portfolios: some outperformed the benchmark, while others underperformed.

These findings illustrate how PCA can reveal underlying market structure while also highlighting that capturing more variance does not necessarily translate into better investment performance.

## What I Learned

This project strengthened my understanding of how dimensionality reduction techniques can be applied beyond conventional statistical analysis, particularly in portfolio construction and financial modelling. I gained practical experience using PCA to identify dominant patterns in correlated asset returns, interpret explained variance, and translate principal components into portfolio weights. I also explored the relationship between portfolio composition and risk-adjusted performance through Sharpe ratio optimization and out-of-sample backtesting. An important takeaway was that explaining a large proportion of market variation and constructing a profitable portfolio are two different objectives; statistical representation alone does not guarantee investment performance.

## Technologies

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data

The project uses historical adjusted closing prices for stocks in the Dow Jones universe, sourced from a local CSV dataset (`Dow_adjcloses.csv`).

Daily percentage returns are derived from the adjusted closing prices and used as the primary input for the PCA analysis.

## Limitations

The analysis relies on historical stock returns and assumes that patterns identified in the training period provide useful information for subsequent portfolio evaluation.

PCA identifies directions of maximum statistical variance, which do not necessarily correspond to the most profitable or least risky investment opportunities. Portfolio performance is also sensitive to the selected assets, observation period, preprocessing decisions, and weighting methodology.

The results should therefore be interpreted as an exploration of PCA-based portfolio construction rather than evidence of a consistently profitable investment strategy.

## Future Improvements

- Explore alternative PCA-based portfolio weighting approaches.
- Compare eigenportfolios with minimum-variance and mean-variance portfolios.
- Introduce transaction costs and portfolio rebalancing.
- Investigate rolling-window PCA and dynamic portfolio weights.
- Evaluate performance across different market conditions.
- Incorporate additional risk-adjusted performance measures.
- Compare PCA with other dimensionality reduction techniques.

## Disclaimer

This project is intended for educational and research purposes. Historical performance and simulated portfolio results do not guarantee future returns and should not be interpreted as investment advice.
