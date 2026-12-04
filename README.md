### Olá, sou o Leonardo 👋

Bacharelado em **Sistemas de Informação** pelo IFPR, concluído em 2026. Trabalho com **Processamento de Linguagem Natural e engenharia de dados**: montar conjuntos de dados com cuidado e verificar se um modelo aprendeu o que parece ter aprendido.

---

#### 🔬 Destaque: TCC (nota A)

**Classificação de Menoridade a partir de Texto em Português Brasileiro: Construção e Avaliação de Conjunto de Dados**

- Construí um conjunto de **82.922 textos** de **8 corpora públicos** de fala e escrita (CHILDES, C-ORAL-BRASIL, PEUL, SP2010, Olimpíada de LP, entre outros), com divisão agrupada por autor para evitar vazamento de dados.
- Com todas as fontes no treino, o **BERTimbau** chega a **F1 macro de 0,79**. No protocolo *leave-one-source-out*, porém, todos os modelos ficam perto do acaso: eles aprendem o **gênero textual de cada fonte**, e não a idade do autor.
- Controles de vocabulário, o efeito das convenções de transcrição e um sinal de idade mais fraco, mas consistente, dentro do mesmo gênero textual (ROC-AUC ≈ 0,67).

📦 [Class-Etaria-PT-BR](https://github.com/LeonardoGirardi/Class-Etaria-PT-BR): o conjunto de dados, distribuído por manifesto SHA-256 e reconstruível em Docker  
🧪 [textage_pt](https://github.com/LeonardoGirardi/textage_pt): o código de pesquisa (coleta, limpeza, modelos e experimentos)

---

#### 🛠️ Outros projetos

| Projeto | O que é | Stack |
|---|---|---|
| [SistemaAtendimento](https://github.com/LeonardoGirardi/SistemaAtendimento) | Sistema de chamados com JWT, Flyway, testes e CI | Java 21, Spring Boot, Angular, PostgreSQL, Docker |
| [Trocaverso](https://github.com/LeonardoGirardi/Trocaverso) | Plataforma de troca de bens e serviços | Java, Spring Boot, JPA, PostgreSQL, Angular |
| [task_manager](https://github.com/LeonardoGirardi/task_manager) | Gerenciador de tarefas web | PHP 8, PostgreSQL, Docker Compose |
| [Ordo](https://github.com/LeonardoGirardi/Ordo-Gerenciador-de-Tarefas) | Kanban e calendário de tarefas | Angular, Express.js, JWT, PostgreSQL |

---

#### 🧰 Ferramentas

**Dados e PLN:** Python · pandas · scikit-learn · Hugging Face Transformers · spaCy  
**Backend e infraestrutura:** Java · Spring Boot · SQL (PostgreSQL, MySQL) · Docker · Git · Linux

---

#### 📫 Contato

[LinkedIn](https://www.linkedin.com/in/leonardo-leal-professional/) · leonardoleal.professional@gmail.com
