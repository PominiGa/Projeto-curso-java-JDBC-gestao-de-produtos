# Gerenciador de Estoque de Produtos 🧾

Pequeno projeto em Java que demonstra um CRUD simples de produtos usando SQLite (JDBC) com uma interface gráfica em JavaFX e também um exemplo de execução via terminal.

---

## ✅ Principais funcionalidades

- CRUD (Criar, Ler, Atualizar, Excluir) de produtos
- Interface gráfica com JavaFX (`ProdutoGUI`) para gerenciamento interativo
- Exemplo de execução por linha de comando (`Main`) que insere e lista produtos
- Script para criar a tabela SQLite (`CriadorTabela`)

---

## 🔧 Requisitos

- Java 11+
- JavaFX
- Não usa build system (Maven/Gradle) por padrão — funciona com compilação direta

---

## 📁 Estrutura do projeto

- `src/`
  - `ConexaoDB.java` - gerencia a conexão JDBC
  - `CriadorTabela.java` - cria a tabela `produtos` no banco SQLite
  - `Produto.java` - modelo de entidade `Produto`
  - `ProdutoDAO.java` - operações de acesso a dados (inserir, listar, atualizar, excluir)
  - `ProdutoGUI.java` - interface JavaFX
  - `Main.java` - demonstração simples via console
  - `styles-produtos.css` - estilos para a GUI
