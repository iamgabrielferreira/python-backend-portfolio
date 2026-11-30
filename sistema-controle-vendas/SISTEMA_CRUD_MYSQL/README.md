# 🗄️ Sistema CRUD MySQL

Sistema de gerenciamento desenvolvido em **Python**, com integração ao banco de dados **MySQL**. A aplicação permite cadastrar, consultar, atualizar e excluir informações de produtos, vendedores e vendas, utilizando uma interface via terminal.

## 🚀 Funcionalidades

- Cadastro de produtos e vendedores
- Registro de vendas
- Consulta de registros
- Atualização e exclusão de informações
- Relatórios de vendas
- Integração com banco de dados MySQL

## 🛠️ Tecnologias utilizadas

- [Python](https://www.python.org/)
- [MySQL](https://www.mysql.com/)
- [PyMySQL](https://pymysql.readthedocs.io/en/latest/)

## 📁 Estrutura do projeto

```text
SISTEMA_CRUD_MYSQL/
├── CRUD.py
├── conexao.py
├── banco.sql
└── README.md
```

## ⚙️ Como executar

**1.** Clone o repositório:

```bash
git clone URL_DO_REPOSITORIO
```

**2.** Instale a dependência:

```bash
pip install PyMySQL
```

**3.** Execute o arquivo `banco.sql` no MySQL para criar a estrutura do banco de dados.

**4.** Configure as credenciais de conexão no arquivo `conexao.py`.

**5.** Inicie a aplicação:

```bash
python CRUD.py
```

## 🎯 Objetivo

Projeto desenvolvido para praticar lógica de programação em Python, operações CRUD, consultas SQL e integração entre aplicações Python e bancos de dados relacionais.
