# 🚀 Sistema de Loja com C# e MySQL

## 📌 Sobre o Projeto

Este projeto consiste no desenvolvimento de um sistema simples de gerenciamento de loja, utilizando **C#** com **Windows Forms** e banco de dados **MySQL**.

A aplicação permite realizar vendas, consultar produtos cadastrados, gerenciar o estoque e acompanhar o histórico de vendas por meio de uma interface gráfica.

Na tela principal, destinada à realização de vendas, o usuário pode selecionar produtos diretamente de uma lista carregada do banco de dados MySQL, informar a quantidade desejada e adicioná-los à lista de compras. Também é possível remover produtos selecionados incorretamente e escolher a forma de pagamento entre cartão, Pix ou dinheiro.

Ao finalizar uma venda, as informações são armazenadas no banco de dados, permitindo que posteriormente sejam consultadas pela área administrativa.

O sistema também possui uma área administrativa protegida por senha, cuja verificação é realizada utilizando hashes gerados com **BCrypt**. Nessa área, é possível cadastrar novos produtos, atualizar preços e quantidades, consultar o estoque, visualizar o histórico de vendas e realizar baixas de produtos.

O objetivo principal do projeto é demonstrar, na prática, a integração entre uma aplicação desktop desenvolvida em C# e um banco de dados MySQL, explorando operações de persistência de dados, gerenciamento de estoque, controle de vendas e utilização de criptografia para proteção de senhas.

---

## 🛠️ Tecnologias Utilizadas

- **C#**: Linguagem de programação utilizada no desenvolvimento da aplicação.
- **.NET**: Plataforma utilizada para execução e desenvolvimento do software.
- **Windows Forms**: Tecnologia utilizada para criação da interface gráfica e interação com o usuário.
- **MySQL**: Sistema gerenciador de banco de dados responsável pelo armazenamento das informações.
- **MySql.Data**: Biblioteca utilizada para estabelecer a conexão e executar operações no banco de dados MySQL.
- **BCrypt.Net**: Biblioteca utilizada para gerar hashes de senhas e verificar credenciais de acesso.
- **XML**: Formato utilizado para gerar um arquivo com informações relacionadas à venda.
- **Aspose.PDF**: Biblioteca presente nas dependências do projeto.

---

## ⚙️ Funcionalidades

### 🛒 Sistema de Vendas
- Carregamento automático dos produtos cadastrados no banco de dados.
- Seleção de produtos por meio de um `ComboBox`.
- Definição da quantidade de cada produto.
- Adição de produtos à lista de compras.
- Remoção de produtos selecionados incorretamente.
- Cálculo automático do valor total da compra.
- Seleção da forma de pagamento entre cartão, Pix ou dinheiro.
- Finalização e registro das vendas no banco de dados.
- Geração de um arquivo XML com informações relacionadas à venda.

### 🔐 Área Administrativa
- Acesso protegido por senha.
- Verificação de credenciais utilizando BCrypt.
- Consulta dos produtos cadastrados.
- Cadastro de novos produtos.
- Atualização dos preços e quantidades dos produtos.
- Pesquisa e filtragem de produtos pelo nome.
- Consulta do histórico de vendas.
- Filtragem das vendas por data.
- Baixa manual de produtos no estoque.
- Baixa automática de produtos com base nos registros de movimentação.
- Atualização da senha de acesso administrativo.

### 🗄️ Gerenciamento de Dados
- Armazenamento dos produtos no MySQL.
- Registro das vendas realizadas.
- Registro temporário das movimentações de estoque.
- Armazenamento dos dados de usuários administrativos.
- Persistência das informações para consultas posteriores.

---

## 🔄 Como Funciona?

O funcionamento da aplicação é dividido principalmente entre o sistema de vendas e a área administrativa.

### 1. Processo de Venda
1. O usuário inicia a aplicação e acessa a tela principal.
2. O sistema estabelece uma conexão com o banco de dados MySQL.
3. Os produtos cadastrados são carregados automaticamente para o `ComboBox`.
4. O usuário seleciona um produto e informa a quantidade desejada.
5. Ao adicionar o produto, o sistema consulta seu preço no banco de dados.
6. O valor correspondente é calculado e somado ao total da compra.
7. Os produtos selecionados são apresentados na interface.
8. O usuário escolhe a forma de pagamento.
9. Ao finalizar a compra, os dados da venda são registrados no banco de dados.
10. O sistema também gera um arquivo XML com informações da operação.

### 2. Acesso Administrativo
1. Na tela principal, o usuário seleciona a opção de acesso administrativo.
2. O sistema apresenta uma tela solicitando a senha.
3. A senha informada é comparada com o hash armazenado no banco de dados utilizando BCrypt.
4. Caso a senha esteja correta, a área administrativa é aberta.
5. Caso contrário, uma mensagem de senha incorreta é apresentada.

### 3. Gerenciamento do Estoque
Na área administrativa, o usuário pode cadastrar produtos, atualizar seus preços e quantidades e consultar as informações disponíveis.

O sistema também permite realizar baixas manuais e automáticas no estoque, utilizando os registros de movimentação armazenados no banco de dados.

### 4. Atualização da Senha
O sistema disponibiliza uma funcionalidade para alteração da senha administrativa. Para realizar a atualização:

1. O usuário informa a senha atual.
2. O sistema verifica a senha utilizando BCrypt.
3. O usuário informa a nova senha e sua confirmação.
4. O sistema verifica se os valores correspondem.
5. Caso todas as verificações sejam aprovadas, um novo hash BCrypt é gerado e armazenado no banco de dados.

---

## 📊 Fluxo de Funcionamento

```text
┌─────────────────────────────────┐
│          APLICAÇÃO C#           │
│                                 │
│          Windows Forms          │
│                                 │
│  ┌───────────────────────────┐  │
│  │       TELA DE VENDAS      │  │
│  │                           │  │
│  │  Seleção de produtos      │  │
│  │  Definição de quantidade  │  │
│  │  Cálculo do valor total   │  │
│  │  Forma de pagamento       │  │
│  │  Finalização da compra   │  │
│  └─────────────┬─────────────┘  │
│                │                │
│                │                │
│  ┌─────────────▼─────────────┐  │
│  │    ÁREA ADMINISTRATIVA    │  │
│  │                           │  │
│  │  Autenticação BCrypt      │  │
│  │  Cadastro de produtos    │  │
│  │  Atualização do estoque  │  │
│  │  Histórico de vendas     │  │
│  │  Baixa de produtos       │  │
│  └─────────────┬─────────────┘  │
└────────────────┼────────────────┘
                 │
                 │ MySql.Data
                 │
                 ▼
┌─────────────────────────────────┐
│          BANCO MYSQL            │
│                                 │
│  ┌───────────────────────────┐  │
│  │         produtos          │  │
│  │                           │  │
│  │  Cadastro e estoque       │  │
│  └───────────────────────────┘  │
│                                 │
│  ┌───────────────────────────┐  │
│  │         tb_lista          │  │
│  │                           │  │
│  │  Histórico de vendas      │  │
│  └───────────────────────────┘  │
│                                 │
│  ┌───────────────────────────┐  │
│  │         tb_update         │  │
│  │                           │  │
│  │  Movimentação de estoque  │  │
│  └───────────────────────────┘  │
│                                 │
│  ┌───────────────────────────┐  │
│  │          usuarios         │  │
│  │                           │  │
│  │  Credenciais administrativas│ │
│  │  Hashes BCrypt             │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

---

## 📂 Estrutura do Projeto

```text
📁 projeto_loja_simples/
│
├── 📄 Program.cs
│
├── 📄 Conn.cs
│
├── 📄 Form1.cs
├── 📄 Form1.Designer.cs
│
├── 📄 Form2.cs
├── 📄 Form2.Designer.cs
│
├── 📄 Form3.cs
├── 📄 Form3.Designer.cs
│
├── 📄 Form4.cs
├── 📄 Form4.Designer.cs
│
└── 📁 Banco de Dados/
    └── 📄 loja_andre.sql
```

| Arquivo | Descrição |
| :--- | :--- |
| `Program.cs` | Contém o ponto de entrada da aplicação e inicializa a tela principal. |
| `Conn.cs` | Centraliza as configurações e a string de conexão com o banco de dados MySQL. |
| `Form1.cs` | Implementa a tela principal de vendas, incluindo seleção de produtos, cálculo de valores e finalização das compras. |
| `Form1.Designer.cs` | Contém os componentes visuais e a configuração da interface de vendas. |
| `Form2.cs` | Implementa a área administrativa, responsável pelo cadastro de produtos, controle de estoque e histórico de vendas. |
