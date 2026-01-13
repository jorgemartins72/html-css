# Aula de CSS3 - Flexbox

Nesta aula, vamos explorar o modelo Flexbox, uma poderosa ferramenta do CSS3 para criar layouts flexíveis e responsivos de forma simples e eficiente.

---

## O que é Flexbox?

Flexbox (Flexible Box Layout) é um modelo de layout unidimensional que organiza os elementos em uma direção (linha ou coluna), facilitando o alinhamento, distribuição e dimensionamento dos itens dentro de um container.

---

## Container Flex

Para usar Flexbox, definimos um container com a propriedade CSS:

```css
.container {
  display: flex;
}
```

Isso transforma os elementos filhos diretos em itens flexíveis.

---

## Direção do Flex

Controla a direção dos itens:

- `flex-direction: row;` (padrão) — itens alinhados em linha, da esquerda para a direita.
- `flex-direction: row-reverse;` — itens em linha, da direita para a esquerda.
- `flex-direction: column;` — itens em coluna, de cima para baixo.
- `flex-direction: column-reverse;` — itens em coluna, de baixo para cima.

---

## Alinhamento no eixo principal (justify-content)

Controla a distribuição dos itens no eixo principal (horizontal por padrão):

- `flex-start` (padrão) — itens alinhados no início.
- `flex-end` — itens alinhados no final.
- `center` — itens centralizados.
- `space-between` — espaço igual entre os itens.
- `space-around` — espaço igual ao redor dos itens.
- `space-evenly` — espaço igual entre e ao redor dos itens.

---

## Alinhamento no eixo transversal (align-items)

Controla o alinhamento dos itens no eixo perpendicular ao principal (vertical por padrão):

- `stretch` (padrão) — itens esticam para preencher o container.
- `flex-start` — itens alinhados ao início.
- `flex-end` — itens alinhados ao final.
- `center` — itens centralizados.
- `baseline` — alinhados pela linha de base do texto.

---

## Flex Wrap

Por padrão, os itens ficam em uma única linha e podem transbordar. Para permitir que os itens quebrem para a próxima linha:

```css
.container {
  flex-wrap: wrap;
}
```

Valores possíveis:

- `nowrap` (padrão) — sem quebra de linha.
- `wrap` — quebra de linha.
- `wrap-reverse` — quebra de linha invertida.

---

## Propriedades dos Itens Flex

- `flex-grow` — define a capacidade do item crescer para preencher espaço disponível.
- `flex-shrink` — define a capacidade do item encolher quando necessário.
- `flex-basis` — tamanho inicial do item antes do crescimento ou encolhimento.
- `flex` — atalho para `flex-grow`, `flex-shrink` e `flex-basis`.
- `align-self` — permite sobrescrever o alinhamento do item individualmente.

---

## Exemplo prático

```html
<div class="container">
  <div class="item">Item 1</div>
  <div class="item">Item 2</div>
  <div class="item">Item 3</div>
</div>
```

```css
.container {
  display: flex;
  flex-direction: row;
  justify-content: space-around;
  align-items: center;
  height: 150px;
  border: 1px solid #ccc;
}

.item {
  background-color: #4CAF50;
  color: white;
  padding: 20px;
  font-size: 18px;
}
```

---

## Resumo

Flexbox é essencial para layouts modernos, facilitando:

- Alinhamento e distribuição flexível.
- Layouts responsivos sem usar floats ou posicionamento complexo.
- Controle fácil sobre o comportamento dos itens em diferentes tamanhos de tela.

---

## Alinhamentos comuns em sites

Além das propriedades básicas do Flexbox, sites costumam usar alinhamentos padrão para garantir boa experiência visual:

- Centralização horizontal e vertical de conteúdos principais.
- Espaçamento uniforme entre elementos de navegação.
- Alinhamento à esquerda para textos e menus.
- Uso de margens automáticas para centralizar containers fixos.

Exemplo para centralizar um container:

```css
.container-centralizado {
  margin-left: auto;
  margin-right: auto;
  max-width: 1200px; /* largura padrão para sites */
  padding: 0 15px; /* espaçamento interno */
}
```

---

## Larguras padrão em sites

Para garantir boa leitura e responsividade, larguras máximas comuns são:

- 960px a 1200px para desktops.
- 320px a 480px para dispositivos móveis.
- Uso de `max-width` para limitar a largura máxima do conteúdo.
- Uso de `width: 100%` para containers fluídos.

Exemplo de container fluído com largura máxima:

```css
.container {
  width: 100%;
  max-width: 1140px;
  margin: 0 auto;
  padding: 0 20px;
}
```

---

### Exercício prático adicional

1. Crie um container centralizado com largura máxima de 1140px e padding lateral.
2. Dentro do container, crie um menu flexível com itens espaçados uniformemente.
3. Experimente alinhar verticalmente os itens do menu.
4. Teste o comportamento do layout em diferentes larguras de tela.

---

Esta extensão da aula Flexbox prepara você para aplicar alinhamentos e larguras padrão em projetos reais, garantindo layouts profissionais e responsivos.

---

## Estilização de Fontes com Google Fonts

O Google Fonts oferece uma vasta biblioteca de fontes gratuitas que podem ser facilmente integradas em seus projetos para melhorar a tipografia.

### Como usar Google Fonts

1. Acesse [https://fonts.google.com](https://fonts.google.com) e escolha a fonte desejada.
2. Copie o link de importação fornecido.

Exemplo de importação no `<head>` do HTML:

```html
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet" />
```

3. Use a fonte no CSS:

```css
body {
  font-family: 'Roboto', sans-serif;
}
```

---

### Exemplo prático

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Exemplo Google Fonts</title>
  <link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@300;600&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Open Sans', sans-serif;
      font-weight: 300;
      font-size: 18px;
      color: #333;
      padding: 20px;
    }
    h1 {
      font-weight: 600;
    }
  </style>
</head>
<body>
  <h1>Exemplo de título com Google Fonts</h1>
  <p>Este parágrafo usa a fonte Open Sans com peso 300.</p>
</body>
</html>
```

---

### Benefícios

- Melhora a legibilidade e estética do site.
- Fácil integração e uso.
