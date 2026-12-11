# ✅ Cypress E2E · TodoMVC e DemoQA

![Cypress](https://img.shields.io/badge/Cypress-17202C?style=flat-square&logo=cypress&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Page Object](https://img.shields.io/badge/Page%20Object-0f1420?style=flat-square)

Automação de testes E2E com **Cypress** em duas aplicações públicas de treino: o **TodoMVC** (lista de tarefas) e o **DemoQA** (elementos de interface).

## 🎯 Cenários cobertos

**Suíte de regressão do TodoMVC**

| Funcionalidade | Validação |
|---|---|
| Tela inicial | Elementos e label do campo de entrada |
| Adição | Um e vários itens na lista |
| Conclusão | Marcar itens como concluídos |
| Filtros | Listas de itens ativos e concluídos |
| Exclusão | Remoção de um item da lista |

**DemoQA**

- Botões (clique simples, duplo e com botão direito)
- Campos de texto e radio buttons

## 🧱 Estrutura

~~~
cypress/
├── e2e/                      # Specs de teste
└── support/
    ├── elements/             # Seletores separados por tela
    ├── pageObjects/          # Ações de cada tela (Page Object)
    └── commands.js           # Comandos customizados
~~~

Os seletores ficam separados das ações e dos testes. Se a tela muda, a correção acontece em um lugar só.

## ▶️ Como executar

~~~bash
npm install
npx cypress open   # modo interativo
npx cypress run    # modo headless
~~~

---

Feito por **Matheus Schon** · [LinkedIn](https://www.linkedin.com/in/matheusschon)
