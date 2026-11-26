# 🎂 Hanna's Birthday — landing page de aniversário

Landing page para uma festa de aniversário, com **contagem regressiva animada** até ao dia da festa, programa do evento, formulário de confirmação de presença (RSVP), lista de sugestões de presentes e animações ao fazer scroll.

🔗 **Demo:** [hanna-birthday-landing.vercel.app](https://hanna-birthday-landing.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat&logo=sass&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Parcel](https://img.shields.io/badge/Parcel-E7A15A?style=flat&logo=parcel&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

---

## 📸 Página completa

<p align="center"><img src="screenshots/pagina-completa.jpg" width="600" alt="Página completa"></p>

## 🔍 Detalhe: contagem regressiva

![Contagem regressiva](screenshots/contador.jpg)

## ✨ Secções

- **Hero** com contagem regressiva em dias, horas, minutos e segundos (com animação `pulse`)
- **Event Schedule**: programa da festa com ícones
- **RSVP**: formulário com nome, email e confirmação, com campos obrigatórios
- **Gift List**: sugestões de presentes
- **Rodapé** com links para redes sociais

## 🧠 O que pratiquei

**JavaScript**
- **Contagem regressiva** com `Date` e `setInterval`, que gera os blocos do contador dinamicamente
- Mensagem automática quando a data da festa chega

**SASS**
- Estilos organizados em **parciais** (`_hero`, `_section`, `_footer`) com o sistema de módulos `@use`
- **Paleta de cores em variáveis** e **gradientes** diferentes em cada secção
- Nomenclatura **BEM** (`hero__contador__item__label`)
- **Animação com `@keyframes`**
- **Media queries** para telemóvel, tablet e modo paisagem

**Outros**
- Animações ao fazer scroll com **AOS**
- Ícones com **Font Awesome** e fonte **Poppins** (Google Fonts)
- Build com **Parcel** (compila o SASS e otimiza as imagens com `sharp`)

## 📁 Estrutura

```
src/
├── images/              # Imagem do hero e favicon
├── scripts/main.js      # Contagem regressiva + AOS
├── styles/
│   ├── _hero.scss
│   ├── _section.scss
│   ├── _footer.scss
│   ├── _variables.scss
│   └── main.scss
└── index.html
```

## ▶️ Como executar

```bash
git clone https://github.com/hannasampaio/hanna-birthday-landing.git
cd hanna-birthday-landing
npm install
npm run dev     # servidor local com recarregamento automático
npm run build   # gera a versão final na pasta dist/
```

## 📚 Contexto

Projeto desenvolvido no âmbito da formação **Full Stack Java da EBAC**, em 2024, para praticar SASS, JavaScript e Parcel num projeto pessoal.

---

Desenvolvido por **Hanna Sampaio** · [LinkedIn](https://www.linkedin.com/in/hannasampaio7/) · [GitHub](https://github.com/hannasampaio)
