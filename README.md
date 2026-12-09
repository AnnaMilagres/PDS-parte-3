# Processamento Digital de Sinais - Estudo Dirigido 3

Este repositório contém as simulações computacionais e o Mini Projeto Integrador desenvolvidos para a disciplina de Processamento Digital de Sinais do curso de Engenharia de Computação (IFPB).

**Aluna:** Anna Milagres Albino de Oliveira - 202311250033  
**Professor:** Moacy Pereira da Silva

## Sobre o Projeto

O objetivo deste estudo é investigar a análise e o projeto de filtros digitais, explorando a resposta em frequência, a magnitude em decibéis, os filtros FIR e IIR, a relação entre polos, zeros e estabilidade, a fase, o atraso de grupo e os métodos de projeto de filtros a partir de especificações.

O repositório culmina num **Mini Projeto Integrador**, que simula a suavização digital do sinal de um sensor de temperatura industrial contaminado por interferência da rede elétrica (60 Hz) e ruído de banda larga. O projeto compara um filtro FIR (janela de Hamming) e um filtro IIR (Butterworth) aplicados ao mesmo sinal.

## Estrutura do Repositório

O repositório está organizado da seguinte forma para facilitar a navegação e a execução dos códigos:

- **`relatorio/`**: Contém o documento final em formato PDF com toda a fundamentação teórica, cálculos analíticos e discussão de resultados.
- **`simulacoes/`**: Contém o ficheiro `simulacoes.ipynb`, que agrupa os códigos das etapas teóricas introdutórias.
- **`mini-projeto/`**: 
  * **`codigo/`**: Contém o ficheiro principal `mini-projeto.ipynb` com o pipeline de filtragem do sinal do sensor de temperatura.
  * **`resultados/`**: Armazena os gráficos exportados gerados durante a análise do sinal e o projeto e a aplicação dos filtros.

## Como Executar

A ferramenta utilizada foi o Python, com as bibliotecas NumPy, SciPy e Matplotlib.

```bash
pip install numpy scipy matplotlib notebook
jupyter notebook
```

Em seguida, abra o notebook desejado e execute todas as células em ordem.

## Principais Resultados

| Métrica | FIR (Hamming) | IIR (Butterworth) |
|---|---|---|
| Ordem | 40 | 4 |
| Atenuação mínima (f ≥ 25 Hz) | 51.16 dB | 48.56 dB |
| MSE (entrada: 1.8866) | 0.0297 | 0.0265 |
| SNR (entrada: 7.02 dB) | 25.14 dB | 25.61 dB |
| Multiplicações por amostra | 41 | 9 |

Os dois filtros atenderam às especificações. O IIR Butterworth foi escolhido para a aplicação pelo menor custo computacional, enquanto o FIR se destaca pela fase linear.
