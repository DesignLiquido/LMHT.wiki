A estrutura `<divisão>` é um contêiner genérico para um conteúdo de fluxo, que de certa forma não representa nada. Ela pode ser utilizada para agrupar elementos para fins de estilos (usando classes ou ids), ou porque eles compartilham valores de atributos. 

Essa estrutura deve ser utilizada somente quando não houver outro elemento de semântica (tal como [`<artigo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22artigo%22) ou  [`<navegação>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22navega%C3%A7%C3%A3o%22).

# Exemplo

```xml
<divisao>
  <paragrafo>
    Qualquer tipo de conteúdo aqui.
  </paragrafo>
</divisao>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do HTML.

# Formas Aceitas
* `divisão`
* `divisao`

# Tradução para HTML

`<divisão>` é traduzido em HTML como [`<div>`](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/div).