# 📦 Sistema de Gerenciamento de Estoque (Java JDBC + JavaFX)

Este projeto é uma aplicação desktop desenvolvida para facilitar o controle de inventário. Ele utiliza a linguagem **Java** com a biblioteca **JavaFX** para a interface gráfica e a API **JDBC** para persistência de dados em um banco de dados **SQLite**.

## Wireframe
```text
+-----------------------------------------------------------------------+
| [X] Gerenciamento de Estoque de Produtos                              |
+-----------------------------------------------------------------------+
|                                                                       |
|  Produto:     [__________________________________________]            |
|                                                                       |
|  Quantidade:  [__________________________________________]            |
|                                                                       |
|  Preço:       [__________________________________________]            |
|                                                                       |
|  Status:      [ Estoque Normal                         [v] ]          |
|                                                                       |
+-----------------------------------------------------------------------+
|                                                                       |
|  [ Adicionar ]   [ Atualizar ]   [ Excluir ]   [ Limpar ]             |
|                                                                       |
+-----------------------------------------------------------------------+
|                                                                       |
|  +------+-----------+--------------+---------+------------------+     |
|  |  ID  |  Produto  |  Quantidade  |  Preço  |      Status      |     |
|  +------+-----------+--------------+---------+------------------+     |
|  |  1   |  Tenis    |      20      |  120.0  |  Estoque Normal  |     |
|  +------+-----------+--------------+---------+------------------+     |
|  |      |           |              |         |                  |     |
|  |      |           |              |         |                  |     |
|  |      |           |              |         |                  |     |
|  +------+-----------+--------------+---------+------------------+     |
|                                                                       |
+-----------------------------------------------------------------------+
```

## 🛠️ Tecnologias e Componentes

### 1. Java Database Connectivity (JDBC)
O JDBC é uma API que permite a conexão entre programas Java e bancos de dados. No projeto, ele gerencia:
* **Driver JDBC**: O conector específico para o SQLite (`sqlite-jdbc-3.46.0.0.jar`).
* **Connection**: Estabelece o canal de comunicação com o arquivo `meu_banco_de_dados.db`.
* **Statement/PreparedStatement**: Utilizados para executar os comandos SQL de forma segura.
* **ResultSet**: Armazena e permite percorrer os resultados de consultas `SELECT`.

### 2. SQLite
Sistema de gerenciamento de banco de dados relacional (RDBMS) leve, eficiente e que não requer configuração de servidor.

### 3. JavaFX & CSS
* **JavaFX**: Utilizado para criar a janela (`Stage`), botões, campos de texto e a tabela de exibição (`TableView`) conforme visualizado no código.
* **CSS**: O arquivo `styles-produtos.css` é responsável pela estilização visual, como as cores e o layout dos componentes.

---

## 📋 Operações de CRUD

A aplicação implementa o ciclo completo de **CRUD** (Create, Read, Update, Delete), utilizando os comandos SQL fundamentais:

| Operação | Comando SQL | Descrição no Projeto |
| :--- | :--- | :--- |
| **Create** (Inserir) | `INSERT` [cite: 131] | ]Adiciona um novo produto (Nome, Quantidade, Preço, Status) ao estoque. |
| **Read** (Consultar) | `SELECT` [cite: 130] | Lista todos os produtos na tabela da interface gráfica. |
| **Update** (Atualizar) | `UPDATE` [cite: 132] | Altera as informações de um produto selecionado. |
| **Delete** (Excluir) | `DELETE` [cite: 133] | Remove um produto do banco de dados através do seu ID. |

---

## 🏗️ Estrutura do Projeto (Arquitetura)

O código está organizado seguindo o padrão de separação de responsabilidades:

* **`Produto.java`**: Classe modelo que representa a entidade com seus atributos e métodos acessores (Getters/Setters).
* **`ConexaoDB.java`**: Responsável por abrir a conexão com o banco de dados.
* **`ProdutoDAO.java`**: Contém a lógica de acesso a dados e os métodos que executam o CRUD.
* **`ProdutoGUI.java`**: Classe principal que monta a interface e gerencia os eventos dos botões.
* **`CriadorTabela.java`**: Executa o comando `CREATE TABLE` para inicializar a estrutura do banco.



---

## ⚙️ Configuração e Execução

### Bibliotecas Requeridas
Certifique-se de que os seguintes arquivos estão no seu diretório `lib` ou configurados no `CLASSPATH`:
1. `sqlite-jdbc-3.46.0.0.jar` 
2. `slf4j-api-1.7.13.jar` 
3. `slf4j-simple-1.7.13.jar`

### Execução via Terminal (VS Code)
Para compilar e rodar o projeto com JavaFX, use os comandos:

```bash
# Compilação
javac --module-path "C:/Caminho/Para/JavaFX/lib" --add-modules javafx.controls,javafx.fxml *.java

# Execução (Incluindo os JARs no Classpath)
java --module-path "C:/Caminho/Para/JavaFX/lib" --add-modules javafx.controls,javafx.fxml -cp ".;lib/*" ProdutoGUI
