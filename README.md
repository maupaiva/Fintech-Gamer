# 🎮 Fintech Gamer — Interface Web

Projeto acadêmico desenvolvido com foco na criação das telas de uma **Fintech voltada para o público Gamer**, recriando os protótipos elaborados na Fase 2 utilizando **HTML5**, **CSS3** e **Tailwind CSS**.

---

## 📋 Sobre o Projeto

Esta aplicação representa a interface visual de uma plataforma financeira pensada para gamers, unindo controle financeiro, design moderno e identidade visual temática. O objetivo da atividade foi aplicar os conceitos de estruturação semântica, estilização responsiva com Tailwind CSS e versionamento de código com Git e GitHub.

---

## 🚀 Tecnologias Utilizadas

* **HTML5** — Estruturação semântica das páginas
* **CSS3** — Estilos base e diretivas do Tailwind
* **Tailwind CSS (CLI)** — Estilização utilitária e responsiva
* **Git & GitHub** — Controle de versão e hospedagem do código

---

## 📁 Estrutura de Pastas

```text
Fintech-Gamer/
├── dist/
│   ├── css/
│   │   └── styles.css      # CSS compilado pelo Tailwind
│   └── index.html          # Página principal da aplicação
├── src/
│   └── input.css           # Arquivo de entrada do Tailwind CSS
├── .gitignore              # Arquivos e pastas ignorados pelo Git
├── package.json            # Dependências e configurações do projeto
└── README.md               # Documentação do projeto
```

---

## ⚙️ Como Executar o Projeto Localmente

### 1. Clonar o repositório
```bash
git clone https://github.com/maupaiva/Fintech-Gamer.git
cd Fintech-Gamer
```

### 2. Instalar as dependências
```bash
npm install
```

### 3. Compilar o Tailwind CSS (modo watch)
Para acompanhar alterações em tempo real e gerar o arquivo final em `dist/css/styles.css`, execute:
```bash
npx @tailwindcss/cli -i ./src/input.css -o ./dist/css/styles.css --watch
```

### 4. Visualizar a aplicação
Abra o arquivo `dist/index.html` diretamente no navegador ou utilize a extensão **Live Server** no VS Code.

---
