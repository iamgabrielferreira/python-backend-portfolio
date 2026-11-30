# 📊 Projeto de Vendas — Relatórios e Estatísticas

Projeto acadêmico desenvolvido em Python com integração ao MySQL, com foco na criação de consultas SQL para análise de dados e geração de relatórios estatísticos sobre vendas.

A aplicação permite extrair informações do banco de dados, calcular indicadores e analisar o desempenho de vendedores e produtos por meio de uma interface via terminal.

## 🚀 Funcionalidades

- 💰 Cálculo do faturamento total
- 👥 Quantidade de vendas por vendedor
- 📈 Cálculo do ticket médio geral e por vendedor
- 🏆 Identificação dos produtos mais vendidos
- 💵 Identificação dos produtos com maior faturamento
- 🏷️ Cálculo do total de descontos concedidos
- 📉 Cálculo do percentual médio de descontos
- 📅 Análise do faturamento diário
- 🥇 Ranking dos três vendedores com maior faturamento

## 🛠️ Tecnologias utilizadas

- [Python](https://www.python.org/) — Desenvolvimento da aplicação e lógica dos relatórios.
- [MySQL](https://www.mysql.com/) — Armazenamento e consulta dos dados.
- [PyMySQL](https://pymysql.readthedocs.io/en/latest/) — Integração entre Python e MySQL.

## 📁 Estrutura do projeto

```text
PROJETO_VENDAS/
│
├── banco.py          # Conexão com o banco de dados
├── main.py     # Consultas e funções estatísticas
├── conexao.py    # conexao com Banco de Dados
└── README.md         # Documentação do projeto
```

## ⚙️ Como executar

**1.** Clone o repositório:

```bash
git clone URL_DO_REPOSITORIO
```

**2.** Acesse a pasta do projeto e instale a dependência:

```bash
pip install PyMySQL
```

**3.** Configure a conexão com o MySQL no arquivo `banco.py`.

**4.** Certifique-se de que o banco de dados esteja criado e contenha as tabelas e os dados necessários para as consultas.

**5.** Execute a aplicação:

```bash
python relatorios.py
```

## 🎯 Objetivo

Projeto acadêmico desenvolvido para praticar consultas SQL, agregações, relacionamentos entre tabelas e manipulação de dados com Python, aplicando esses conhecimentos na construção de relatórios e indicadores de desempenho de vendas.
