# Aula de CSS3 - Introdução aos Estilos

Nesta aula, vamos abordar as três principais formas de aplicar estilos CSS em uma página HTML:

1. Código Inline
2. Bloco <style>
3. Importação de arquivo externo .css

---

## 1. Código Inline

O código inline é a aplicação direta do estilo no próprio elemento HTML, usando o atributo `style`.

Exemplo:

```html
<p style="color: blue; font-size: 18px;">Este texto está azul e com fonte maior.</p>
```

**Vantagens:**
- Rápido para aplicar estilos específicos e únicos.
- Útil para testes rápidos.

**Desvantagens:**
- Dificulta a manutenção e reutilização.
- Mistura conteúdo com apresentação, o que não é uma boa prática.

---

## 2. Bloco <style>

O bloco `<style>` é usado para definir estilos CSS dentro do próprio arquivo HTML, geralmente dentro do `<head>`.

Exemplo:

```html
<head>
  <style>
    p {
      color: green;
      font-size: 20px;
    }
  </style>
</head>
<body>
  <p>Este texto está verde e maior.</p>
</body>
```

**Vantagens:**
- Centraliza os estilos no documento.
- Facilita a manutenção em um único arquivo.

**Desvantagens:**
- Estilos ficam restritos ao arquivo HTML.
- Não reaproveitável em outras páginas.

---

## 3. Importando arquivo .css externo

A forma mais recomendada para projetos maiores é importar um arquivo CSS externo usando a tag `<link>` no `<head>`.

Exemplo:

```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <p>Este texto será estilizado pelo arquivo externo.</p>
</body>
```

Arquivo `styles.css`:

```css
p {
  color: red;
  font-size: 22px;
}
```

**Vantagens:**
- Separa conteúdo (HTML) da apresentação (CSS).
- Facilita a reutilização e manutenção dos estilos.
- Permite cache do arquivo CSS pelo navegador, melhorando performance.

---

### Resumo

| Método           | Vantagens                  | Desvantagens                  |
|------------------|----------------------------|------------------------------|
| Inline           | Rápido e direto            | Difícil manutenção e reutilização |
| Bloco <style> | Centralizado no HTML       | Não reutilizável entre páginas |
| Arquivo externo  | Separação e reutilização   | Requer arquivo adicional      |

---

### Exercício prático

1. Crie um arquivo HTML que contenha um parágrafo estilizado com código inline.
2. Adicione um bloco `<style>` para estilizar outro parágrafo.
3. Crie um arquivo CSS externo e importe-o para estilizar um terceiro parágrafo.

---

Esta aula serve como base para entender as formas de aplicar CSS3 em seus projetos. Nas próximas aulas, aprofundaremos nas propriedades e seletores CSS.
