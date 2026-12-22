# study-ai
# 📚 StudyAI — Assistente de Estudos com Inteligência Artificial

> Uma aplicação web interativa em Python que transforma anotações, textos e PDFs de aula em resumos estruturados, flashcards e quizzes de revisão usando a API do Gemini.

![Demonstração do StudyAI](assets/demo.png)
<!-- Dica: quando o projeto estiver pronto, tire um print da tela e salve como assets/demo.png -->

---

## 🎯 Sobre o Projeto

Estudar para provas e revisar conteúdos extensos exige muito tempo. O **StudyAI** nasceu como um projeto prático de portfólio durante o **Bacharelado em Inteligência Artificial da Univesp** para automatizar a criação de materiais de revisão.

A proposta é simples: o estudante cola um texto (ou envia um arquivo `.pdf` / `.txt`) e escolhe como quer revisar o conteúdo.

### Funcionalidades
- [x] Colagem de texto livre ou upload de arquivos `.txt` e `.pdf`
- [x] Geração de **resumo em tópicos** com os pontos principais
- [x] Criação de **quiz interativo** (perguntas de múltipla escolha com gabarito explicado)
- [ ] Exportar o resumo e o quiz em PDF *(próxima melhoria)*
- [ ] Salvar histórico de estudos localmente *(próxima melhoria)*

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python 3.10+
- **Interface Web:** [Streamlit](https://streamlit.io/)
- **Inteligência Artificial:** [Google Gemini API](https://ai.google.dev/) (`google-genai`)
- **Leitura de arquivos:** `pypdf` (para extrair texto de PDFs)
- **Boas práticas:** `python-dotenv` (para proteger a chave da API)

---

## 📂 Estrutura de Pastas

```text
study-ai/
├── assets/
│   └── demo.png          # Print ou GIF da aplicação funcionando
├── .env.example          # Modelo de configuração da chave de API
├── .gitignore            # Impede o envio de arquivos sensíveis ao GitHub
├── app.py                # Código principal da interface e lógica
├── requirements.txt      # Lista de bibliotecas necessárias
└── README.md             # Documentação do projeto
