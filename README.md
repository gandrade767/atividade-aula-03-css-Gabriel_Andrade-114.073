# Atividade Aula 04 - Layout, Responsividade e Ecossistema

## Tema da página

O tema escolhido foi uma assistência técnica de computadores chamada **ByteCare**.

A página apresenta informações sobre a empresa, os serviços oferecidos e como funciona o atendimento ao cliente.

O projeto foi iniciado nas atividades anteriores e evoluído nesta atividade com a aplicação de conceitos de **layout responsivo, Flexbox, CSS Grid, Media Query e Mobile-first**.

## Tecnologias utilizadas

- HTML5
- CSS3
- Flexbox
- CSS Grid
- Media Queries

## Estrutura da página

A página foi organizada nas seguintes seções:

- Cabeçalho com o nome e slogan da ByteCare.
- Menu de navegação com links para as principais seções.
- Seção inicial apresentando a assistência técnica.
- Seção de serviços utilizando cards.
- Seção explicando como funciona o atendimento.
- Botão para contato por e-mail.
- Rodapé com informações da empresa.

## Cores escolhidas

As principais cores utilizadas no projeto foram:

- Azul escuro `#1e3a5f` no cabeçalho, títulos e botão de contato.
- Azul mais escuro `#14283f` no menu de navegação e rodapé.
- Cinza claro `#f4f4f4` no fundo da página.
- Branco no fundo das seções.
- Cinza escuro `#333333` nos textos.

As cores foram escolhidas para manter uma identidade visual relacionada à tecnologia e deixar a interface simples e organizada.

## Uso da propriedade Display

A propriedade `display` foi utilizada em diferentes partes da página para controlar o comportamento dos elementos.

Exemplos utilizados:

- `display: block`
- `display: inline-block`
- `display: flex`
- `display: grid`

O botão de contato utiliza `inline-block`, enquanto o menu de navegação e a seção inicial utilizam Flexbox.

## Flexbox

O Flexbox foi utilizado principalmente no menu de navegação e na seção inicial da página.

Foram utilizadas propriedades como:

```css
display: flex;
flex-direction: column;
justify-content: center;
align-items: center;
gap: 0.5rem;
flex-wrap: wrap;
```

No celular, os elementos ficam organizados principalmente em coluna.

Em telas maiores, a direção dos elementos é alterada para que eles fiquem lado a lado.

## CSS Grid

O CSS Grid foi utilizado para organizar os serviços oferecidos pela ByteCare.

No celular, os cards aparecem em apenas uma coluna:

```css
grid-template-columns: 1fr;
```

Em telas médias, passam a aparecer em duas colunas:

```css
grid-template-columns: repeat(2, 1fr);
```

Em telas maiores, os serviços são organizados em três colunas:

```css
grid-template-columns: repeat(3, 1fr);
```

Também foi utilizada a propriedade `gap` para criar espaçamento entre os cards.

## Responsividade

A página foi desenvolvida para funcionar em diferentes tamanhos de tela.

O conteúdo não apenas diminui de tamanho, mas também muda de organização conforme o espaço disponível.

### Celular

- Menu em coluna.
- Conteúdo da seção inicial empilhado.
- Serviços organizados em uma coluna.
- Imagem redimensionada proporcionalmente.

### Tela maior

- Menu organizado horizontalmente.
- Texto e imagem da seção inicial ficam lado a lado.
- Cards de serviços são distribuídos em duas ou três colunas.

## Mobile-first

O projeto utiliza a abordagem **Mobile-first**.

Isso significa que o CSS principal foi desenvolvido inicialmente pensando em telas menores.

Depois, foram utilizadas Media Queries para adaptar o layout para telas maiores.

Exemplo:

```css
@media (min-width: 768px) {
    /* Alterações para telas maiores */
}
```

Também foi utilizado outro breakpoint para telas maiores:

```css
@media (min-width: 1024px) {
    /* Alterações para desktops */
}
```

## Viewport

Para garantir que a página seja exibida corretamente em dispositivos móveis, foi utilizada a meta tag:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## Unidades relativas

Foram utilizadas unidades relativas para deixar o layout mais flexível e responsivo.

Entre elas:

- `%`
- `rem`
- `fr`

Exemplos:

```css
width: 90%;
padding: 1.5rem;
grid-template-columns: 1fr;
```

Isso evita que toda a interface dependa apenas de medidas fixas em `px`.

## Box Model

Foi utilizada a propriedade:

```css
box-sizing: border-box;
```

Ela faz com que o `padding` e a `border` sejam considerados no tamanho total dos elementos.

Também foram utilizados:

- `margin` para espaçamentos externos.
- `padding` para espaçamentos internos.
- `border-radius` para arredondamento dos elementos.

## Organização do código

O arquivo CSS foi dividido em partes para facilitar a leitura e manutenção, como:

- Configurações gerais.
- Cabeçalho.
- Menu.
- Conteúdo.
- Seção inicial.
- Serviços.
- Botão.
- Rodapé.
- Media Queries.

Essa organização facilita localizar e modificar cada parte do projeto.

## Testes de responsividade

A página foi testada utilizando as ferramentas de desenvolvedor do navegador.

Foram testados diferentes tamanhos de tela para verificar:

- Organização do menu.
- Posicionamento dos elementos.
- Alteração das colunas dos serviços.
- Redimensionamento das imagens.
- Comportamento dos cards.

## Dificuldades encontradas

Uma das principais dificuldades foi entender como reorganizar os elementos para diferentes tamanhos de tela, sem apenas diminuir o conteúdo.

A solução foi utilizar Flexbox, CSS Grid e Media Queries.

Também foi necessário entender melhor a abordagem Mobile-first, desenvolvendo primeiro o layout para telas menores e adicionando posteriormente as alterações para telas maiores.

## Resultado

O projeto ByteCare passou a possuir um layout responsivo, capaz de se adaptar a celulares, tablets e computadores, mantendo uma interface organizada e de fácil navegação.