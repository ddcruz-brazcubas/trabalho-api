# 🚀 Projeto Base - Sistema CRUD Java + PostgreSQL

## 📋 Descrição

Este é um projeto base funcional que demonstra a implementação de um sistema CRUD completo em Java com PostgreSQL. O projeto serve como ponto de partida para o desenvolvimento do Projeto Integrado POO + BD.

## 🎯 Características

- ✅ Arquitetura limpa e organizada (Clean Architecture)
- ✅ Conexão com PostgreSQL via JDBC
- ✅ CRUD completo implementado
- ✅ Interface via linha de comando (CMD)
- ✅ Tratamento de exceções
- ✅ Javadoc completo
- ✅ Código limpo e bem documentado
- ✅ Exemplo funcional com entidade Usuario (genérica)

## 📁 Estrutura do Projeto

```
Projeto-Base/
├── src/
│   ├── model/              # Entidades do domínio
│   │   └── Usuario.java
│   ├── dao/                # Data Access Objects (acesso ao BD)
│   │   ├── ConexaoBD.java
│   │   └── UsuarioDAO.java
│   ├── util/               # Classes utilitárias
│   │   └── MenuUtil.java
│   └── Main.java           # Classe principal com menu
├── database/
│   ├── create_database.sql # Script de criação do banco
│   └── insert_sample_data.sql # Dados de exemplo
├── lib/
│   └── postgresql-42.7.2.jar # Driver JDBC PostgreSQL
└── README.md
```

## 🔧 Pré-requisitos

1. **Java JDK 17** ou superior
2. **PostgreSQL 14** ou superior
3. **IDE** (IntelliJ IDEA, Eclipse, VS Code, etc.)

## ⚙️ Configuração

### 1. Configurar o Banco de Dados

```bash
# Criar o banco de dados
psql -U postgres
CREATE DATABASE projeto_integrado;
\q

# Executar o script de criação
psql -U postgres -d projeto_integrado -f database/create_database.sql

# (Opcional) Inserir dados de exemplo
psql -U postgres -d projeto_integrado -f database/insert_sample_data.sql
```

### 2. Configurar a Conexão

Edite o arquivo `src/dao/ConexaoBD.java` e ajuste as credenciais:

```java
private static final String URL = "jdbc:postgresql://localhost:5432/projeto_integrado";
private static final String USER = "postgres";
private static final String PASSWORD = "sua_senha";
```

### 3. Compilar o Projeto

```bash
# Compilar (Windows)
javac -cp "lib/*;." -d bin src/model/*.java src/dao/*.java src/util/*.java src/Main.java

# Compilar (Linux/Mac)
javac -cp "lib/*:." -d bin src/model/*.java src/dao/*.java src/util/*.java src/Main.java
```

### 4. Executar o Projeto

```bash
# Executar (Windows)
java -cp "bin;lib/*" Main

# Executar (Linux/Mac)
java -cp "bin:lib/*" Main
```

## 🎮 Como Usar

Ao executar o programa, você verá um menu interativo:

```
========================================
    SISTEMA DE GERENCIAMENTO
========================================
1. Listar todos os usuários
2. Buscar usuário por ID
3. Cadastrar novo usuário
4. Atualizar usuário
5. Excluir usuário
0. Sair
========================================
Escolha uma opção:
```

### Operações Disponíveis

1. **Listar**: Exibe todos os usuários cadastrados
2. **Buscar**: Busca um usuário específico pelo ID
3. **Cadastrar**: Adiciona um novo usuário ao banco
4. **Atualizar**: Modifica os dados de um usuário existente
5. **Excluir**: Remove um usuário do banco

## 📚 Conceitos Implementados

### POO (Programação Orientada a Objetos)
- ✅ **Encapsulamento**: Atributos privados com getters/setters
- ✅ **Abstração**: Separação de responsabilidades (Model, DAO, Util)
- ✅ **Tratamento de Exceções**: Try-catch em operações críticas

### Banco de Dados
- ✅ **CRUD Completo**: Create, Read, Update, Delete
- ✅ **Conexão JDBC**: Gerenciamento de conexões
- ✅ **PreparedStatement**: Prevenção de SQL Injection
- ✅ **Transações**: Commit e rollback

## 🔄 Adaptando para Seu Projeto

Para adaptar este projeto base ao seu tema (Delivery, E-commerce ou Academia):

1. **Analise os arquivos de exemplo** (`Usuario.java`, `UsuarioDAO.java`, `Main.java`)
2. **Crie suas próprias entidades** seguindo os requisitos do seu tema
3. **Implemente os DAOs** para cada entidade com CRUD completo
4. **Desenvolva os scripts SQL** para criar suas tabelas
5. **Expanda o menu** para incluir todas as funcionalidades
6. **Implemente a regra de negócio complexa** do seu tema

**Consulte o arquivo `GUIA-ADAPTACAO.md` para orientações detalhadas.**

## 📖 Javadoc

Para gerar a documentação:

```bash
javadoc -d docs -sourcepath src -subpackages model:dao:util -encoding UTF-8 -charset UTF-8
```

## 🐛 Troubleshooting

### Erro: "No suitable driver found"
- Verifique se o arquivo `postgresql-42.7.2.jar` está na pasta `lib/`
- Certifique-se de incluir o driver no classpath ao compilar/executar

### Erro: "Connection refused"
- Verifique se o PostgreSQL está rodando
- Confirme o host, porta e nome do banco
- Teste a conexão: `psql -U postgres -d projeto_integrado`

### Erro: "Authentication failed"
- Verifique usuário e senha em `ConexaoBD.java`
- Confirme as permissões do usuário no PostgreSQL

## 💡 Dicas de Desenvolvimento

1. **Sempre teste a conexão** antes de implementar novas funcionalidades
2. **Use PreparedStatement** para evitar SQL Injection
3. **Feche recursos** (Connection, Statement, ResultSet) no finally ou use try-with-resources
4. **Documente seu código** com Javadoc
5. **Trate exceções** de forma apropriada
6. **Valide entradas** do usuário antes de processar

## 📞 Suporte

Em caso de dúvidas:
- Consulte os professores de POO e BD
- Revise a documentação do projeto
- Analise os comentários no código

---

**Versão:** 1.0  
**Data:** Março/2026  
**Autores:** Professores POO + BD
