# Correção do Erro de Geração de ID (SQLite)

Este projeto foi corrigido para resolver o erro de persistência de entidades no banco de dados SQLite:

**Erro Original:** `Unable to extract generated-keys ResultSet [not implemented by SQLite JDBC driver]`

## Correção Aplicada

O erro ocorria porque o driver JDBC do SQLite não suporta a forma como o Hibernate tenta recuperar o ID gerado automaticamente (chave primária) após a inserção.

### Alteração nas Entidades JPA

A estratégia de geração de chave primária (`@GeneratedValue`) foi alterada nas seguintes classes:

- `Produtor.java`
- `Atividade.java`
- `Visita.java`

**Antes:**
```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

**Depois:**
```java
@Id
@GeneratedValue(strategy = GenerationType.AUTO)
private Long id;
```

Ao usar `GenerationType.AUTO`, o Hibernate escolhe a melhor estratégia para o dialeto configurado. Combinado com o dialeto `org.hibernate.community.dialect.SQLiteDialect` no `application.properties`, isso permite que o Hibernate use uma abordagem compatível com o SQLite para gerar e recuperar os IDs.

## Como Executar

1.  **Certifique-se de que o Java 17 está instalado.**
2.  **Compile e execute o projeto com Maven:**
    ```bash
    mvn clean install
    mvn spring-boot:run
    ```
3.  **Acesse a aplicação:**
    ```
    http://localhost:8080
    ```

O banco de dados `produtordb.sqlite` será criado automaticamente na raiz do projeto.

## Estrutura do Projeto (SQLite)

- **Banco de Dados**: SQLite (arquivo `produtordb.sqlite`)
- **Dependências**: `sqlite-jdbc` e `hibernate-community-dialects`
- **Dialeto Hibernate**: `org.hibernate.community.dialect.SQLiteDialect`
- **Estratégia de ID**: `GenerationType.AUTO`

Esta versão do projeto está totalmente funcional com o SQLite.
