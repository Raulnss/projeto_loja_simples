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
| `Form2.cs` | Implementa a área administrativa, responsável pelo cadastro de produtos, gerenciamento do estoque e consulta de vendas. |
| `Form2.Designer.cs` | Contém os componentes visuais da área administrativa. |
| `Form3.cs` | Implementa a tela de autenticação para acesso administrativo. |
| `Form3.Designer.cs` | Contém os componentes visuais da tela de autenticação. |
| `Form4.cs` | Implementa a funcionalidade de atualização da senha administrativa. |
| `Form4.Designer.cs` | Contém os componentes visuais da tela de atualização de senha. |
| `loja_andre.sql` | Script SQL responsável pela criação do banco de dados e das tabelas utilizadas pela aplicação. |

---

## 🗄️ Estrutura do Banco de Dados

O projeto utiliza um banco de dados MySQL chamado `loja_andre`, composto por quatro tabelas principais.

### Tabela: `produtos`
Responsável pelo armazenamento dos produtos disponíveis na loja.

| Campo | Descrição |
| :--- | :--- |
| `cd_id` | Identificador único do produto. |
| `nm_produto` | Nome do produto. |
| `vl_produto` | Valor do produto. |
| `qt_produto` | Quantidade disponível em estoque. |

### Tabela: `tb_lista`
Responsável pelo armazenamento do histórico de vendas.

| Campo | Descrição |
| :--- | :--- |
| `cd_id` | Identificador único do registro. |
| `dt_venda` | Data da venda. |
| `hr_venda` | Horário da venda. |
| `ds_lista` | Descrição contendo as informações da compra. |

### Tabela: `tb_update`
Responsável pelo armazenamento temporário das movimentações de produtos relacionadas às vendas.

| Campo | Descrição |
| :--- | :--- |
| `cd_id` | Identificador único do registro. |
| `dt_produto` | Data da movimentação. |
| `hr_venda` | Horário da movimentação. |
| `nm_produto` | Nome do produto movimentado. |
| `qt_produto` | Quantidade movimentada. |

### Tabela: `usuarios`
Responsável pelo armazenamento das credenciais administrativas.

| Campo | Descrição |
| :--- | :--- |
| `cd_id` | Identificador único do usuário. |
| `nm_user` | Nome do usuário. |
| `sn_user` | Hash da senha administrativa gerado com BCrypt. |

---

## 💻 Como Executar o Projeto

### Pré-requisitos
Antes de executar a aplicação, é necessário possuir:

- Windows com suporte ao ambiente .NET utilizado pelo projeto.
- .NET SDK compatível com a versão do projeto.
- Visual Studio ou outro ambiente compatível com Windows Forms.
- Servidor MySQL instalado e em execução.
- MySQL Workbench ou outra ferramenta para gerenciamento do banco de dados.

> **Importante:** O servidor MySQL precisa estar em execução e o banco de dados deve estar configurado corretamente. Sem essa conexão, a aplicação não conseguirá executar suas operações de consulta e armazenamento.

### 1. Clone o repositório

```bash
git clone https://github.com/Raulnss/projeto_loja_simples.git
```

### 2. Entre na pasta do projeto

```bash
cd projeto_loja_simples
```

### 3. Configure o banco de dados
Abra o MySQL Workbench ou outra ferramenta de gerenciamento MySQL.

Execute o script SQL disponibilizado no projeto para criar o banco de dados `loja_andre` e suas respectivas tabelas.

### 4. Configure a conexão
Abra o arquivo `Conn.cs` e verifique as configurações de conexão:

```csharp
static private string server = "localhost";
static private string banco = "loja_andre";
static private int port = 3306;
static private string user = "root";
static private string pass = "";
```

Caso seu servidor MySQL utilize outras credenciais, altere os valores de usuário e senha conforme sua configuração.

### 5. Configure o usuário administrativo
A tabela `usuarios` precisa possuir um registro administrativo com uma senha armazenada em formato de hash BCrypt.

O projeto utiliza essa informação para validar o acesso à área administrativa.

### 6. Abra o projeto
Abra a solução ou o arquivo de projeto no Visual Studio, restaure as dependências necessárias e compile a aplicação.

### 7. Execute o sistema
Após a configuração do banco de dados e das dependências, execute o projeto pelo Visual Studio.

A tela principal de vendas será apresentada.

---

## 🔐 Segurança e Criptografia

Um dos recursos interessantes deste projeto é a utilização da biblioteca **BCrypt.Net** para proteção da senha administrativa.

Em vez de armazenar a senha original diretamente no banco de dados, o sistema utiliza a função `HashPassword()` para gerar um hash.

Na autenticação, a função `Verify()` compara a senha informada com o hash armazenado, permitindo verificar se a credencial está correta sem precisar recuperar a senha original.

O projeto também permite atualizar a senha administrativa, gerando um novo hash para a nova credencial.

> **Observação:** O BCrypt é utilizado para proteger as senhas administrativas, mas isso não significa que todas as informações da aplicação estejam criptografadas. A conexão com o banco de dados, por exemplo, precisa ser configurada adequadamente para um ambiente de produção.

---

## ⚠️ Observações Importantes

- O projeto depende de um servidor MySQL ativo para funcionar.
- O banco de dados `loja_andre` precisa ser criado antes da execução.
- As credenciais de conexão devem corresponder à configuração do servidor MySQL.
- A tabela `usuarios` precisa conter um registro com senha em hash BCrypt para permitir o acesso administrativo.
- O sistema foi desenvolvido com finalidade educacional e demonstra conceitos básicos de gerenciamento de lojas e persistência de dados.
- O projeto utiliza campos de texto para representar preços e quantidades no banco de dados; em aplicações comerciais, é recomendável utilizar tipos numéricos apropriados e implementar validações mais rigorosas.
- As credenciais do banco de dados não devem ficar expostas diretamente no código-fonte em aplicações reais.

---

## 🎯 Objetivo de Aprendizado

Este projeto foi desenvolvido com o propósito de praticar conceitos fundamentais do desenvolvimento de software, especialmente:

- Desenvolvimento de aplicações desktop utilizando C#.
- Criação de interfaces gráficas com Windows Forms.
- Integração entre C# e MySQL.
- Estabelecimento de conexões com bancos de dados.
- Execução de comandos SQL utilizando `MySql.Data`.
- Operações CRUD (Create, Read, Update e Delete).
- Gerenciamento de produtos e controle de estoque.
- Registro e consulta de vendas.
- Manipulação de dados utilizando parâmetros SQL.
- Implementação de autenticação administrativa.
- Utilização de BCrypt para geração e verificação de hashes.
- Geração de arquivos XML utilizando C#.

---

## 👨‍💻 Autor

Desenvolvido por **Raulnss** como projeto de estudo para praticar desenvolvimento desktop com C#, integração com MySQL, gerenciamento de estoque, controle de vendas e conceitos de segurança utilizando BCrypt.

🔗 **Repositório:** [https://github.com/Raulnss/projeto_loja_simples](https://github.com/Raulnss/projeto_loja_simples)

⭐ Se este projeto foi útil para seus estudos, considere deixar uma estrela no repositório!
