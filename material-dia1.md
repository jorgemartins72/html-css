# Material de Apoio - Dia 1: Fundamentos de HTML

## Introdução ao HTML Semântico
- O que é HTML semântico e por que usar
- Principais tags semânticas: <header>, <nav>, <main>, <section>, <article>, <footer>

## Estrutura Básica de um Documento HTML
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Título da Página</title>
</head>
<body>
  <!-- Conteúdo aqui -->
</body>
</html>
```

## Elementos Essenciais
- Títulos: <h1> a <h6>
- Parágrafos: <p>
- Listas: ordenadas (<ol>) e não ordenadas (<ul>)
- Links: <a href="url">Texto</a>
- Imagens: <img src="caminho" alt="descrição">

## Formulários Básicos
- Inputs: texto, email, senha, botão
- Labels para acessibilidade
- Exemplo simples:
```html
<form>
  <label for="nome">Nome:</label>
  <input type="text" id="nome" name="nome" />
  <button type="submit">Enviar</button>
</form>
```

## Navegação entre Páginas
- Uso de links para criar navegação entre páginas HTML
- Exemplo:
```html
<nav>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="pagina1.html">Página 1</a></li>
    <li><a href="pagina2.html">Página 2</a></li>
  </ul>
</nav>
```

## Exercício Prático
- Criar uma página principal com navegação para duas páginas adicionais
- Usar tags semânticas para estruturar o conteúdo
- Incluir formulários simples e links de navegação

---

Este material pode ser usado para guiar a aula e servir de referência para os alunos.