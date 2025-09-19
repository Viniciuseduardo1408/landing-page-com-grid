# Landing Page - Agência XYZ

Este é um projeto de uma landing page responsiva para uma agência fictícia chamada "Agência XYZ". O objetivo foi criar uma página moderna, visualmente agradável e funcional, utilizando apenas HTML5 e CSS3, com foco em boas práticas de layout, semântica e responsividade.

## ✨ Features

-   **Design Responsivo:** Totalmente adaptável para diferentes tamanhos de tela, desde dispositivos móveis pequenos até desktops grandes.
-   **Layout com CSS Grid:** A estrutura principal da página foi construída utilizando CSS Grid Layout, proporcionando um alinhamento robusto e flexível.
-   **Menu Hambúrguer com Puro CSS:** O menu de navegação para dispositivos móveis foi implementado sem a necessidade de JavaScript, utilizando a técnica "Checkbox Hack".
-   **Animações e Transições Suaves:** Efeitos sutis de hover e uma animação no hero section para melhorar a experiência do usuário.
-   **Estrutura Semântica:** Uso de tags HTML5 semânticas (`<header>`, `<section>`, `<footer>`, `<nav>`) para melhor acessibilidade e SEO.

## 💻 Tecnologias Utilizadas

O projeto foi desenvolvido utilizando as seguintes tecnologias:

-   **HTML5:** Para a estrutura e conteúdo da página.
-   **CSS3:** Para estilização, layout e responsividade.
    -   CSS Grid Layout e Flexbox para o posicionamento dos elementos.
    -   Media Queries para o design responsivo.
    -   Variáveis CSS (Custom Properties) para fácil manutenção de cores e tamanhos.
    -   Keyframes para animações.
-   **Google Fonts:** Para a fonte "Roboto".
-   **Font Awesome:** Para os ícones das redes sociais no rodapé.

## 📁 Estrutura de Arquivos

O projeto está organizado da seguinte forma para facilitar a manutenção:

```
/
|-- index.html          # Arquivo principal da página
|-- src/
|   |-- css/
|   |   |-- style.css         # Estilos principais (Grid, seções)
|   |   |-- menu.css          # Estilos do menu de navegação e responsivo
|   |   |-- reset.css         # Reset de estilos padrão do navegador
|   |   |-- variables.css     # Definição das variáveis CSS
|   |   |-- font-awesome.css  # Biblioteca de ícones
|   |
|   |-- images/
|   |   |-- (todas as imagens utilizadas no projeto)
|
|-- README.md           # Este arquivo
```

## 🚀 Como Executar o Projeto

Como este é um projeto front-end estático, você não precisa de um servidor. Basta seguir os passos:

1.  Clone o repositório:
    ```bash
    git clone [https://github.com/seu-usuario/nome-do-repositorio.git](https://github.com/seu-usuario/nome-do-repositorio.git)
    ```
2.  Navegue até o diretório do projeto:
    ```bash
    cd nome-do-repositorio
    ```
3.  Abra o arquivo `index.html` no seu navegador de preferência.

E pronto! A página será carregada localmente.

## 💡 Destaque do Código: Menu Hambúrguer com Puro CSS

Um dos recursos mais interessantes deste projeto é o menu mobile, que funciona sem uma única linha de JavaScript. A lógica é baseada na pseudo-classe `:checked` de um `<input type="checkbox">` e no combinador de irmãos (`~`).

**HTML:**
```html
<nav>
    <input type="checkbox" id="menu-hamburguer" />

    <label for="menu-hamburguer">
        <div class="menu">
            <span class="hamburguer"></span>
        </div>
    </label>

    <ul>
        </ul>
</nav>
```

**CSS:**
```css
/* Esconde o checkbox real */
.header input {
    display: none;
}

/* Quando o input está marcado (clicado), mostra o menu 'ul' */
.header input:checked ~ ul {
    display: block;
}

/* Anima o ícone de hambúrguer para um "X" quando o input está marcado */
.header input:checked ~ label .hamburguer {
    transform: rotate(45deg);
}

.header input:checked ~ label .hamburguer::before {
    transform: rotate(90deg);
    top: 0;
}

.header input:checked ~ label .hamburguer::after {
    transform: rotate(90deg);
    bottom: 0;
}
```

## 📧 Contato

**Seu Nome Completo**

**GitHub:** [seu-usuario](https://github.com/seu-usuario)
**LinkedIn:** [Seu Nome](https://www.linkedin.com/in/seu-perfil)
**Email:** seu-email@exemplo.com
