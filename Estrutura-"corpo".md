A estrutura `<corpo>` representa o conteúdo de um documento LMHT. É permitido somente uma estrutura `<corpo>` por documento.

# Exemplo

```xml
<lmht>
  <cabeca>
    <titulo1> Título do Documento </titulo1>
  </cabeca>

  <corpo>
    <titulo1> Cabeçalho </titulo1>
    <paragrafo> Primeiro parágrafo. </paragrafo>
  </corpo>
</lmht>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do HTML.

# Tradução para HTML

`<corpo>` é traduzido em HTML como [`<body>`](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/body).