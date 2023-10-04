A estrutura `<escatel>` é parte do conjunto de tecnologia [Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components) — um espaço reservado dentro de um componente web que você pode preencher com sua própria marcação, o que permite criar árvores DOM separadas e apresentá-las juntas.

# Exemplo

```xml
<divisao>
  <titulo4> Atributos </titulo4>
  <escatel nome="atributos"><p> Nenhum </p></slot>
</divisao>
```

# Atributos

`nome`: Especifica o nome do escatel.

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do HTML.

# Tradução para HTML

`<escatel>` é traduzido em HTML como [`<slot>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/slot).