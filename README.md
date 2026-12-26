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
│   └── style.css
│
├── data/
│   ├── necessidades.json
│   └── produtos.json
│
├── img/
│   ├── brecho/
│   │   └── teste.py
│   │
│   ├── logos/
│   │   ├── background_igreja.png
│   │   ├── logo_diaconia_IECLB.png
│   │   ├── logo_IECLB.png
│   │   ├── logo_igreja_branco.png
│   │   ├── logo_igreja_preto.png
│   │   ├── logo_missao_diaconal1.png
│   │   ├── logo_missao_diaconal2.png
│   │   ├── logo_missao_diaconal3.png
│   │   └── logo_missao_diaconal4.png
│   │
│   └── missao_diaconal/
│       ├── culto_10_11.jpeg
│       ├── aula-culinaria-setembro-2026.jpg
│       ├── brecho-11-08-2026.jpg
│       ├── cestas_basicas.jpeg
│       ├── culto_10_11.jpeg
│       ├── culto-04-08-2026.jpg
│       ├── culto-08-09-2026.jpg
│       ├── culto-15-09-2026.jpg
│       ├── curso_culinaria_2025.jpeg
│       ├── curso_culinaria_2026.jpeg
│       ├── dia_das_criancas.jpg
│       ├── dia_das_criancas1.jpg
│       ├── dia_das_criancas2.jpg
│       ├── dia_das_criancas3.jpg
│       └── momento-das-criancas-02-06-2026
│
├── js/
│   ├── main.js
│   └── vitrine.js
│
├── ajudar.html
├── brecho.html
├── index.html
├── GUIA.md
└── README.md
```

## 📜 LICENSE

© 2026 luterana-pirabeiraba. All rights reserved.
This repository is public for GitHub Pages deployment purposes. No permission is granted to copy, modify, distribute, or reuse the source code without prior written permission.
