# Frontend Mentor - Solução do Desafio App Gerador de Conselhos

Essa é uma solução do desafio [App Gerador de Conselhos, do Frontend Mentor](https://www.frontendmentor.io/challenges/advice-generator-app-QdUG-13db).


## Índice

- [Visão geral](#visao-geral)
  - [O desafio](#o-desafio)
  - [Capturas de tela](#capturas-de-tela)
- [Meu processo](#meu-processo)
  - [Construído com](#construido-com)
  - [O que eu aprendi](#o-que-eu-aprendi)
- [Autor](#autor)


## Visão geral

### O desafio

Os usuário devem ser capazes de visualizar um layout otimizado para o aplicativo dependendo do tamanho da tela utilizada.

### Capturas de tela

![](./src/images/captura-de-tela-1.png)
![](./src/images/captura-de-tela-2.png)


## Meu processo

### Construído com

- HTML5:
  - Tags semânticas
- CSS3:
  - Flexbox
  - Media queries

### O que eu aprendi

Em comparação com último desafio feito, tive um bom progresso. O flexbox está se tornando cada vez mais simplificado para mim. Já este desafio foi ótimo para que eu colocasse em prática a responsividade através de imagens, pois um dos elementos visuais, que é uma imagem, é grande demais para dispositivos pequenos. Tive que usar a tag picture, para que a responsividade funcionasse bem. 

Esta é a parte do código na qual foi imprescindível para a responsividade:

```html
    <picture class="card-divisor">
      <source media="(max-width: 576px)" srcset="./src/images/pattern-divider-mobile.svg">
      <img src="./src/images/pattern-divider-desktop.svg" alt="divisor entre texto e botão">
    </picture>
```
```css
@media (max-width: 576px) {
    .main-card {
        width: 90vw;
        transform: translateX(-10px);
    }
    
    .main-card .card-advice {
    font-size: 16px;
}
}
```


## Autor

- Linkedin - [Diassis Guerreiro](https://www.linkedin.com/in/diassis-guerreiro/)
- Instagram - [@_di4ssis](https://www.instagram.com/_di4ssis)