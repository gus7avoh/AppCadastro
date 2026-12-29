# AppCadastro

Aplicação desktop em Java para cadastro de usuários, com interface gráfica em **Swing** e dados salvos em **MySQL**.

## Funcionalidades

- Cadastrar usuários com nome, e-mail, telefone e senha
- Listar os usuários em uma tabela
- Editar os dados de um usuário
- Excluir usuários

## Tecnologias

- Java e Swing
- MySQL, com MySQL Connector/J
- Maven
- Docker, para executar o banco

## Como executar

Pré-requisitos: JDK 25, Maven e Docker. O projeto também compila no JDK 17, acrescentando `-Dmaven.compiler.release=17` ao comando do Maven.

Inicie o banco de dados:

```bash
docker run --name appcadastro-mysql -e MYSQL_ROOT_PASSWORD=root -p 127.0.0.1:3306:3306 -d mysql:8.4
```

Quando o MySQL terminar de iniciar, execute a aplicação:

```bash
git clone https://github.com/gus7avoh/AppCadastro.git
cd AppCadastro
mvn compile exec:java
```

O banco `app_db` e a tabela `usuarios` são criados automaticamente. A conexão usa o usuário e a senha `root`, definidos em `MySQLRepository.java`.

## Estrutura

| Classe | Responsabilidade |
| --- | --- |
| `MenuPrincipal` | Janela inicial e ponto de entrada |
| `FormCadastro` | Cadastro de usuários |
| `FormListagem` | Listagem em tabela |
| `EditUser` | Edição de usuários |
| `DeleteUsuario` | Exclusão de usuários |
| `MySQLRepository` | Conexão e comandos SQL (singleton) |
| `Usuario` | Modelo de dados |

## Limitações

É um projeto de estudo: as senhas são salvas em texto puro e a credencial do banco está no código. Não use dados reais.

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
