# AV3 — Análise de Dados / Big Data

## Identificação

- **Aluno:** Gabriel Henrique Alves Santana
- **Projeto:** Análise de preços de produtos eletrônicos com Python
- **Data de validação:** 03/12/2026

## Sobre o projeto

Este projeto realiza uma análise exploratória de dados de produtos eletrônicos, buscando identificar características comerciais associadas ao preço.

A análise utiliza Python e contempla etapas de qualidade dos dados, tratamento/limpeza, estatística descritiva, correlação, comparações, visualizações, interpretação dos resultados e testes de software.

## Pergunta de negócio

Quais características comerciais dos produtos eletrônicos apresentam maior associação com o preço?

## Estrutura do repositório

```text
AV3-Analise-de-Dados-Big-Data/
├── AV3_Gabriel_Henrique_Alves_Santana.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── dados/
│   └── README.md
└── docs/
    └── ENTREGA.md
```

## Dataset

A base utilizada é pública e foi obtida do projeto:

https://github.com/ujjwalbhatta/ecommerce-product-success-predictor

Arquivo utilizado:

`data/processed/amazon_electronics_clean.csv`

URL direta utilizada pelo notebook:

https://raw.githubusercontent.com/ujjwalbhatta/ecommerce-product-success-predictor/main/data/processed/amazon_electronics_clean.csv

O notebook utiliza a URL da base para permitir a reprodução da análise, portanto o CSV original não precisa ser versionado neste repositório.

## Como executar

### Google Colab

1. Abra o arquivo `AV3_Gabriel_Henrique_Alves_Santana.ipynb` no Google Colab.
2. Execute as células na ordem.
3. O notebook baixa a base pela URL configurada em `URL_DATASET`.

### Jupyter Notebook

Instale as dependências:

```bash
pip install -r requirements.txt
```

Depois abra:

```text
AV3_Gabriel_Henrique_Alves_Santana.ipynb
```

e execute as células na ordem.

## Qualidade dos dados e testes

O projeto contempla:

- diagnóstico da qualidade antes da limpeza;
- identificação e tratamento de dados inválidos;
- tratamento de duplicatas;
- tratamento de preços inválidos;
- avaliação de valores ausentes;
- avaliação da necessidade de normalização;
- estatística descritiva;
- correlações e comparações entre grupos;
- visualizações;
- interpretação dos resultados;
- conclusão e limitações;
- avaliação de qualidade segundo Garvin e McCall;
- ações de SQA;
- métricas de qualidade;
- testes unitários;
- testes de integração, validação e sistema planejados;
- casos de teste caixa-preta e caixa-branca;
- testes automatizados com `unittest`.

## Reprodutibilidade

A análise parte da fonte pública indicada acima e não depende de arquivos gerados previamente para iniciar o processamento.

## Links da entrega

> **Preencher estes links antes da entrega final.**

- **GitHub:** https://github.com/Gabriel0Reborn/avr-nirton
- **Vídeo:** PENDENTE — inserir a URL após publicar a apresentação.

O link do GitHub deve apontar para este repositório. O link do vídeo deve estar acessível para a avaliação.

## Autor

**Gabriel Henrique Alves Santana**
