A estrutura `<sem-script>` define uma seção de lmht a ser inserida se um tipo de script não é suportado pela página ou se o script está desativado no navegador.

# Exemplo

```xml
<sem-script>
  <!-- referência a arquivo externo -->
  <a href="https://github.com/DesignLiquido/LMHT"> Link Externo </a>
</sem-script>
<paragrafo> Parágrafo seguinte </paragrafo>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do HTML.

# Tradução para HTML

`<sem-script>` é traduzido em HTML como [`<noscript>`](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/noscript).