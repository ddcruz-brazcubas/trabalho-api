# 🔄 Guia de Adaptação do Projeto Base

## 📋 Visão Geral

Este guia explica como adaptar o projeto base para cada um dos três temas do Projeto Integrado: **Delivery**, **E-commerce** ou **Academia**.

O projeto base fornece uma estrutura funcional com CRUD completo que serve como **referência** para você desenvolver seu próprio sistema.

---

## 🎯 Estrutura Atual do Projeto Base

```
Projeto-Base/
├── src/
│   ├── model/              # Entidade Usuario (exemplo genérico)
│   ├── dao/                # ConexaoBD + UsuarioDAO (padrões a seguir)
│   ├── util/               # MenuUtil (utilitários reutilizáveis)
│   └── Main.java           # Menu principal (estrutura base)
├── database/               # Scripts SQL (exemplo de estrutura)
└── lib/                    # Driver JDBC
```

---

## 🔧 Passos para Adaptação

### 1️⃣ Criar Novas Entidades (Model)

Analise `Usuario.java` como referência e crie suas próprias entidades conforme os requisitos do seu tema.

**Entidades necessárias por tema:**

- **Delivery:** Restaurante, Produto, Cliente, Entregador, Pedido, ItemPedido
- **E-commerce:** Categoria, Produto, Cliente, Pedido, Fornecedor, ItemPedido, ProdutoFornecedor, ProdutoCategoria
- **Academia:** Aluno, Instrutor, Plano, Aula, Frequencia, InscricaoAula

**Diretrizes:**
- ✅ Use encapsulamento (atributos privados)
- ✅ Implemente construtores adequados
- ✅ Crie getters e setters
- ✅ Adicione métodos auxiliares quando necessário
- ✅ Documente com Javadoc

---

### 2️⃣ Criar Scripts SQL (Database)

Analise `create_database.sql` como referência e desenvolva seus próprios scripts SQL.

**Diretrizes:**
- ✅ Use `SERIAL` para IDs auto-incrementais
- ✅ Defina `NOT NULL` para campos obrigatórios
- ✅ Use `CHECK` para validações de dados
- ✅ Implemente `FOREIGN KEY` para relacionamentos
- ✅ Considere `ON DELETE CASCADE` quando apropriado
- ✅ Adicione índices em colunas frequentemente consultadas
- ✅ Documente suas tabelas com `COMMENT ON`

---

### 3️⃣ Criar Classes DAO

Analise `UsuarioDAO.java` como referência e implemente seus próprios DAOs seguindo o mesmo padrão.

**Métodos CRUD obrigatórios:**
- `inserir(Entidade)` - retorna boolean
- `buscarPorId(int)` - retorna Entidade ou null
- `listarTodos()` - retorna List<Entidade>
- `atualizar(Entidade)` - retorna boolean
- `excluir(int)` - retorna boolean

**Diretrizes:**
- ✅ Use `PreparedStatement` para evitar SQL Injection
- ✅ Sempre use try-with-resources para gerenciar conexões
- ✅ Trate exceções adequadamente
- ✅ Crie métodos auxiliares quando necessário
- ✅ Documente com Javadoc

---

### 4️⃣ Expandir o Menu Principal

Analise `Main.java` e adapte para incluir menus para todas as suas entidades.

**Estrutura sugerida:**
- Menu principal com opções para cada entidade
- Submenus com operações CRUD para cada entidade
- Opções específicas para funcionalidades do tema

---

### 5️⃣ Implementar Regras de Negócio Complexas

Implemente a regra de negócio complexa específica do seu tema conforme descrito nos requisitos.

**Abordagens possíveis:**
- Criar classes utilitárias específicas (ex: `CalculadoraPedido`, `GerenciadorEstoque`, `ValidadorInscricao`)
- Implementar métodos específicos nos DAOs
- Adicionar lógica nos métodos do menu principal

**Consulte os requisitos do seu tema para detalhes da regra de negócio complexa.**

---

## 📚 Checklist de Adaptação

### Estrutura Básica
- [ ] Criar todas as classes de entidade (model)
- [ ] Criar todos os scripts SQL (database)
- [ ] Criar todas as classes DAO
- [ ] Adaptar o menu principal
- [ ] Testar conexão com banco de dados

### CRUD Completo
- [ ] Implementar Create para todas as entidades
- [ ] Implementar Read (buscar e listar) para todas
- [ ] Implementar Update para todas as entidades
- [ ] Implementar Delete para todas as entidades
- [ ] Testar cada operação CRUD

### Relacionamentos
- [ ] Implementar relacionamentos 1:N
- [ ] Implementar relacionamentos N:N (tabelas intermediárias)
- [ ] Criar métodos para consultas com JOIN
- [ ] Testar integridade referencial

### Regras de Negócio
- [ ] Implementar regra de negócio complexa do tema
- [ ] Adicionar validações necessárias
- [ ] Criar métodos auxiliares de cálculo
- [ ] Testar cenários da regra de negócio

### Documentação
- [ ] Adicionar Javadoc em todas as classes
- [ ] Documentar métodos públicos
- [ ] Comentar código complexo
- [ ] Atualizar README com informações do tema

### Testes
- [ ] Testar cada funcionalidade individualmente
- [ ] Testar fluxos completos
- [ ] Testar casos de erro
- [ ] Validar dados no banco de dados

---

## 💡 Dicas Importantes

1. **Estude o Código Base:** Analise cuidadosamente os arquivos de exemplo antes de começar
2. **Planeje Antes de Codificar:** Desenhe o modelo de dados e a estrutura de classes
3. **Implemente Incrementalmente:** Uma entidade por vez, testando cada passo
4. **Pesquise:** Use a documentação do Java e PostgreSQL quando necessário
5. **Teste Constantemente:** Valide cada funcionalidade antes de avançar
6. **Documente:** Mantenha Javadoc e comentários atualizados
7. **Use Git:** Commits frequentes ajudam a não perder trabalho

---

## 🆘 Recursos de Apoio

- **Documentação Java:** https://docs.oracle.com/en/java/
- **PostgreSQL Docs:** https://www.postgresql.org/docs/
- **JDBC Tutorial:** https://docs.oracle.com/javase/tutorial/jdbc/
- **Arquivos de Exemplo:** Analise `Usuario.java`, `UsuarioDAO.java` e `Main.java`

---

**Desenvolva seu projeto com autonomia e criatividade! 🚀**
