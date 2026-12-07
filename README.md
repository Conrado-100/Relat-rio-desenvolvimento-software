# 📚 Curso de Desenvolvimento de Software

[![Acessar o Curso Online](https://img.shields.io/badge/▶%20Acessar%20o%20Curso-Online-blue?style=for-the-badge&logo=github)](https://conrado-100.github.io/Relat-rio-desenvolvimento-software/)

Curso interativo sobre **Desenvolvimento de Software**, organizado em **duas etapas progressivas** (11 módulos no total), desde os fundamentos de Engenharia de Software até práticas avançadas de metodologias ágeis, testes, DevOps, arquitetura e evolução de sistemas.

O projeto foi desenvolvido como uma aplicação web estática utilizando HTML, CSS e JavaScript puro, podendo ser executado localmente ou publicado através do GitHub Pages.

---

## 🎯 Objetivo

O objetivo deste projeto é organizar os principais conceitos estudados durante o desenvolvimento de software em uma sequência de aprendizagem progressiva.

A proposta é começar pelos conceitos fundamentais e avançar gradualmente para assuntos mais complexos, utilizando:

- 📖 Explicações teóricas
- 💡 Exemplos práticos
- 📊 Diagramas (SVG)
- ✅ Checklists de aprendizagem
- 🧠 Quizzes interativos
- 📈 Sistema de acompanhamento de progresso (via `localStorage`)
- 🔄 Conteúdo organizado de forma incremental
- 🏆 Avaliação final desbloqueada apenas ao concluir 100% do curso

---

## 📚 Estrutura do Curso

O conteúdo está dividido em **11 módulos**, separados em duas etapas lógicas.

### 🟢 Etapa 1 — Fundamentos e Processos

#### Módulo 1 — Fundamentos e Engenharia de Software
Introdução aos conceitos fundamentais de desenvolvimento de software.
* O que é software; Engenharia de Software; Ciclo de vida; Modelo Cascata; Metodologias Ágeis; Desenvolvimento incremental; KISS; Happy Path; MVP; Entrevistas; Stakeholders; Usuários; Elicitação, Especificação e Validação de requisitos.

#### Módulo 2 — Requisitos e Modelagem
Aprofundamento da análise dos requisitos e da representação do sistema.
* Requisitos de usuário, funcionais e não funcionais; Casos de uso; UML; Atores; Fronteira do sistema; Escopo; Histórias de usuário; Story Points; Backlog; Refatoração.

#### Módulo 3 — Processos de Software, Prototipação e Agile
* Modelos Cascata e Incremental; Prototipação; Integração e Configuração; Scrum, Sprint, Backlog; Story Points (Fibonacci).

#### Módulo 4 — Desenvolvimento, Arquitetura e Validação
* Definição de Stack; Arquitetura; MVC; Serviços e APIs; Boas práticas; Refatoração; Testes Unitários, Integração, Performance e Segurança; Mocks; Pytest.

#### Módulo 5 — Evolução, Segurança e Governança
* Manutenção; Dependências e Vulnerabilidades; Hard Delete e Soft Delete; Logs e Auditoria; PII, LGPD, NDA; Encoding; Software COTS.

---

### 🔵 Etapa 2 — Aprofundamento Técnico

#### Módulo 6 — Metodologias Ágeis e Scrum
* Manifesto Ágil; Scrum (Product Owner, Scrum Master, Sprint); XP, Kanban, FDD, TDD; Story Points; Homem-hora.

#### Módulo 7 — Ferramentas, Gestão e Prototipagem
* IDEs (VS Code, IntelliJ, Eclipse, Unity); Prototipagem (Figma, Sketch); Ferramentas de gestão (Jira, Trello, Slack); Software COTS.

#### Módulo 8 — Qualidade e Estratégias de Teste
* Verificação vs. Validação; Pirâmide de Testes; Alfa, Beta, Smoke, Regressão, Carga, Segurança, E2E; TDD; Ferramentas (JUnit, Playwright, Postman, K6).

#### Módulo 9 — DevOps, Nuvem e Operações
* Computação em Nuvem (IaaS, PaaS, SaaS); Deploy; CI/CD (GitHub Actions); Hotfix; Rollback; Killswitch.

#### Módulo 10 — Arquitetura e Projeto de Software
* Projeto de Arquitetura, Banco de Dados e Interface; Modelo Espiral; Análise de riscos.

#### Módulo 11 — Manutenção, Evolução e Legado
* Leis de Lehman; Custos de Manutenção; Engenharia Reversa; Reengenharia; Decommission; Sistemas Legados.

---

## 🏆 Avaliação Final

Após concluir os 11 módulos (marcando todos os checklists), o usuário desbloqueia a página de **Questões Finais** (`questoes-finais.html`), um simulado com 15 questões objetivas cobrindo todo o conteúdo do curso, com correção automática na tela.

---

## 🧭 Organização do Projeto

A estrutura principal do projeto é:

```text
/
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   ├── progress.js
│   └── quiz.js
│
└── modulos/
    ├── modulo-1.html
    ├── modulo-2.html
    ├── modulo-3.html
    ├── modulo-4.html
    ├── modulo-5.html
    ├── modulo-6.html
    ├── modulo-7.html
    ├── modulo-8.html
    ├── modulo-9.html
    ├── modulo-10.html
    ├── modulo-11.html
    └── questoes-finais.html
