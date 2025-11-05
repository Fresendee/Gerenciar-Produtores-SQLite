# 🚀 Guia Rápido de Execução no IntelliJ IDEA

## ⚡ Passos Rápidos

### 1️⃣ Abrir o Projeto
- Abra o **IntelliJ IDEA**
- **File → Open**
- Selecione a pasta `produtor-rural-completo`
- Aguarde o Maven baixar as dependências

### 2️⃣ Configurar Java 17
- **File → Project Structure** (Ctrl+Alt+Shift+S)
- Em **Project**, selecione **SDK: Java 17**
- Se não tiver Java 17, clique em **Download JDK** e escolha **Oracle OpenJDK 17**

### 3️⃣ Executar
**Opção A - Via Interface:**
1. Navegue até `src/main/java/com/exemplo/produtorrural/ProdutorRuralApplication.java`
2. Clique no ícone ▶️ verde ao lado da classe
3. Selecione **Run 'ProdutorRuralApplication'**

**Opção B - Via Terminal IntelliJ:**
```bash
mvn spring-boot:run
```

**Opção C - Via JAR (se já compilou):**
```bash
java -jar target/produtor-rural-0.0.1-SNAPSHOT.jar
```

### 4️⃣ Acessar
Abra o navegador em: **http://localhost:8080**

---

## ✅ Verificações

### Se der erro de porta ocupada:
Altere em `src/main/resources/application.properties`:
```properties
server.port=8081
```

### Se der erro de Java:
Certifique-se de ter **Java 17** instalado:
```bash
java -version
```

### Se as dependências não baixarem:
No IntelliJ: **Maven (aba lateral) → Reload All Maven Projects**

---

## 📱 Funcionalidades Disponíveis

1. **Produtores** - Cadastro completo de produtores rurais
2. **Atividades** - Registro de cultivos e criação de animais
3. **Visitas** - Documentação de visitas técnicas

---

## 🗄️ Banco de Dados

O arquivo `produtordb.sqlite` será criado automaticamente na raiz do projeto na primeira execução. Não precisa configurar nada!

---

## 🎯 Pronto para Usar!

O sistema está 100% funcional e pronto para ser executado no IntelliJ IDEA.
