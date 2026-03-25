# 📝 Instruções de Compilação e Execução

## 🔧 Pré-requisitos

- Java JDK 17 ou superior instalado
- PostgreSQL 14 ou superior instalado e rodando
- Driver JDBC do PostgreSQL (já incluído em `lib/postgresql-42.7.2.jar`)

## 📦 Estrutura de Diretórios

```
Projeto-Base/
├── src/                    # Código-fonte Java
├── bin/                    # Arquivos compilados (.class) - será criado
├── lib/                    # Bibliotecas externas (JDBC)
├── database/               # Scripts SQL
└── docs/                   # Documentação Javadoc - será criado
```

## 🗄️ Configurar Banco de Dados

### 1. Criar o banco de dados

```bash
# Conectar ao PostgreSQL
psql -U postgres

# Criar o banco
CREATE DATABASE projeto_integrado;

# Sair
\q
```

### 2. Executar scripts SQL

```bash
# Criar tabelas
psql -U postgres -d projeto_integrado -f database/create_database.sql

# Inserir dados de exemplo (opcional)
psql -U postgres -d projeto_integrado -f database/insert_sample_data.sql
```

### 3. Configurar credenciais

Edite o arquivo `src/dao/ConexaoBD.java` e ajuste:
- URL do banco
- Usuário
- Senha

## 💻 Compilar o Projeto

### Windows (PowerShell ou CMD)

```powershell
# Criar diretório bin se não existir
mkdir bin

# Compilar todos os arquivos
javac -cp "lib/*;." -d bin -encoding UTF-8 src/model/*.java src/dao/*.java src/util/*.java src/Main.java
```

### Linux / macOS

```bash
# Criar diretório bin se não existir
mkdir -p bin

# Compilar todos os arquivos
javac -cp "lib/*:." -d bin -encoding UTF-8 src/model/*.java src/dao/*.java src/util/*.java src/Main.java
```

## ▶️ Executar o Projeto

### Windows

```powershell
java -cp "bin;lib/*" Main
```

### Linux / macOS

```bash
java -cp "bin:lib/*" Main
```

## 📚 Gerar Documentação Javadoc

### Windows

```powershell
# Criar diretório docs se não existir
mkdir docs

# Gerar Javadoc
javadoc -d docs -sourcepath src -subpackages model:dao:util -encoding UTF-8 -charset UTF-8 -cp "lib/*"
```

### Linux / macOS

```bash
# Criar diretório docs se não existir
mkdir -p docs

# Gerar Javadoc
javadoc -d docs -sourcepath src -subpackages model:dao:util -encoding UTF-8 -charset UTF-8 -cp "lib/*"
```

Após gerar, abra `docs/index.html` no navegador.

## 🔍 Verificar Compilação

Se a compilação foi bem-sucedida, você verá os arquivos `.class` em:
```
bin/
├── Main.class
├── model/
│   └── Produto.class
├── dao/
│   ├── ConexaoBD.class
│   └── ProdutoDAO.class
└── util/
    └── MenuUtil.class
```

## ⚠️ Problemas Comuns

### Erro: "javac não é reconhecido"
- Verifique se o Java JDK está instalado: `java -version`
- Adicione o Java ao PATH do sistema

### Erro: "package does not exist"
- Certifique-se de estar no diretório raiz do projeto
- Verifique se todos os arquivos estão nos pacotes corretos

### Erro: "No suitable driver found"
- Verifique se o arquivo `postgresql-42.7.2.jar` está em `lib/`
- Certifique-se de incluir `lib/*` no classpath

### Erro: "Connection refused"
- Verifique se o PostgreSQL está rodando
- Teste: `psql -U postgres -d projeto_integrado`

### Erro: "Authentication failed"
- Verifique usuário e senha em `ConexaoBD.java`

## 🚀 Script de Compilação Rápida

### Windows (compile.bat)

Crie um arquivo `compile.bat`:
```batch
@echo off
echo Compilando projeto...
if not exist bin mkdir bin
javac -cp "lib/*;." -d bin -encoding UTF-8 src/model/*.java src/dao/*.java src/util/*.java src/Main.java
if %errorlevel% == 0 (
    echo Compilacao concluida com sucesso!
) else (
    echo Erro na compilacao!
)
pause
```

### Linux/macOS (compile.sh)

Crie um arquivo `compile.sh`:
```bash
#!/bin/bash
echo "Compilando projeto..."
mkdir -p bin
javac -cp "lib/*:." -d bin -encoding UTF-8 src/model/*.java src/dao/*.java src/util/*.java src/Main.java
if [ $? -eq 0 ]; then
    echo "Compilação concluída com sucesso!"
else
    echo "Erro na compilação!"
fi
```

Torne executável: `chmod +x compile.sh`

## 🎮 Script de Execução Rápida

### Windows (run.bat)

Crie um arquivo `run.bat`:
```batch
@echo off
java -cp "bin;lib/*" Main
pause
```

### Linux/macOS (run.sh)

Crie um arquivo `run.sh`:
```bash
#!/bin/bash
java -cp "bin:lib/*" Main
```

Torne executável: `chmod +x run.sh`

## 📖 Usando uma IDE

### IntelliJ IDEA

1. Abra o projeto: `File > Open` → selecione a pasta `Projeto-Base`
2. Adicione a biblioteca: `File > Project Structure > Libraries > + > Java`
3. Selecione `lib/postgresql-42.7.2.jar`
4. Execute: Clique direito em `Main.java` → `Run 'Main.main()'`

### Eclipse

1. Importe o projeto: `File > Import > Existing Projects into Workspace`
2. Adicione a biblioteca: Clique direito no projeto → `Build Path > Add External Archives`
3. Selecione `lib/postgresql-42.7.2.jar`
4. Execute: Clique direito em `Main.java` → `Run As > Java Application`

### VS Code

1. Abra a pasta do projeto
2. Instale a extensão "Extension Pack for Java"
3. O VS Code detectará automaticamente o projeto
4. Execute: Clique em "Run" acima do método `main`

---

**Dica:** Sempre compile o projeto após fazer alterações no código!
