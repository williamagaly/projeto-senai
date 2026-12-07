# 🎮 LH Games — projeto-senai

Site de uma loja de jogos, feito como projeto do SENAI.

A página inicial tem menu, busca, carrossel de banners e uma vitrine com os jogos mais vendidos, com foto, descrição, preço e botão de compra. A página de login tem o formulário de acesso e o cadastro de uma conta nova.

---

## ✨ O que o site tem

- **Página inicial (`index.html`)**
  - Menu: Promoções, Console, Jogos e Login
  - Busca por produto
  - Carrossel com 3 banners
  - Seção “OS MAIS VENDIDOS” com 3 jogos em destaque
- **Login e cadastro (`login.html`)**
  - Formulário de login (usuário e senha)
  - Formulário “Criar minha conta” (usuário, e-mail e senha)
  - Botão “Voltar ao topo”

---

## 🛠️ Tecnologias

- HTML e CSS (`css/estilo.css`)
- JavaScript (`js/script.js`)
- jQuery (`js/jquery-script.js`)
- Bootstrap 5.2.2

> Neste repositório está o front-end do site. Não há arquivos de back-end (PHP/MySQL) aqui.

---

## 📁 Estrutura

```
projeto-senai/
├── index.html
├── login.html
├── css/
│   └── estilo.css
├── js/
│   ├── script.js
│   └── jquery-script.js
└── img/
    ├── logo.png
    ├── banner1.PNG
    ├── banner2.PNG
    ├── banner3.PNG
    ├── jogo1.PNG
    ├── jogo2.PNG
    └── jogo3.PNG
```

---

## 🚀 Como rodar

É um site estático, não precisa instalar nada. Basta abrir o arquivo `index.html` no navegador, ou servir a pasta com um servidor local simples:

```bash
# na pasta do projeto
python -m http.server 8000
```

Depois abra http://localhost:8000 no navegador.

---

## 🎓 Contexto

Projeto desenvolvido durante a formação Full-Stack do SENAI.

---

## 👤 Autor

**William Santos** — [@williamagaly](https://github.com/williamagaly)
