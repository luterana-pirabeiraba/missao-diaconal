# Missão Diaconal — Igreja Luterana de Pirabeiraba

Repositório do site institucional da **Missão Diaconal**, pertencente à Igreja Luterana de Pirabeiraba.

O projeto pode ser acessado em:  
👉 [https://luterana-pirabeiraba.github.io/missao-diaconal/](https://luterana-pirabeiraba.github.io/missao-diaconal/)

---

## 📋 Sobre o Projeto

O site visa apresentar o propósito da Missão Diaconal à comunidade, divulgar as suas ações, prestar informações de contato/localização e permitir que a equipe mantenha a lista de necessidades atualizada de forma simples.

---

## ⚙️ Atualização de Conteúdo

Para atualizar os produtos do brechó ou a lista de necessidades, editar diretamente os arquivos na raiz do projeto:
- **produtos.json**: Cadastro e alteração dos itens exibidos na página do brechó.
- **necessidades**.json: Cadastro de itens que a diaconia precisa no momento.

Para uma instrução mais detalhada, confirir o [Guia](./GUIA.md).

## 🛠️ Arquitetura Técnica

O site ainda é **estático** (isto é, HTML5, CSS3 e JavaScript puro), construído sem dependência de frameworks ou sistemas de backend complexos, possuindo assim, melhor performance e facilidade de manutenção.

### Organização de Pastas e Arquivos
```text
missao-diaconal/
│
├── css/
│   └── style.css                  # Estilos visuais do projeto
│
├── data/
│   ├── necessidades.json          # Cadastro de necessidades e demandas
│   └── produtos.json              # Dados dos produtos disponíveis
│
├── img/
│   ├── brecho/                    # Imagens e arquivos relacionados ao brechó
│   │
│   ├── logos/                     # Logotipos, marcas e imagens institucionais
│   │
│   └── missao_diaconal/           # Fotografias de eventos, cultos, cursos,
│                                  # ações sociais e atividades da missão
│
├── js/
│   ├── main.js                    # Funcionalidades principais do site
│   └── vitrine.js                 # Funcionalidades da vitrine de produtos
│
├── ajudar.html                    # Página de divulgação das necessidades e
│                                  # formas de ajudar
│
├── brecho.html                    # Página do brechó solidário
│
├── index.html                     # Página inicial do projeto
│
├── GUIA.md                        # Guia de utilização e orientações
│
└── README.md                      # Documentação geral do projeto
```

## 📜 LICENSE

© 2026 luterana-pirabeiraba. All rights reserved.
This repository is public for GitHub Pages deployment purposes. No permission is granted to copy, modify, distribute, or reuse the source code without prior written permission.
