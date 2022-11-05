Declara um conjunto agrupado de links para serem navegados na página, seja esses links internos ou de endereços externos

Algumas observações: 
* Nem todos os links precisam estar dentro da estrutura `<navegação>`
* Pode ser utilizada como recurso de acessibilidade para leitores de tela voltados para pessoas com deficiência visual, com o intuito de filtrar o que deve ser exibido e o que não deve na renderização inicial do navegador

# Exemplo
````html
<navegacao>
  <ligacao href="/html/"> HTML </ligacao>
  <ligacao href="/css/"> CSS </ligacao>
  <ligacao href="/js/"> JavaScript </ligacao>
  <ligacao href="/python/"> CSS </ligacao>
</navegacao>
````
# Atributos
Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) de LMHT

# Formas aceitas
* `navegacao`
* `navegação`

# Estruturas relacionadas
* [`<ligação>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22liga%C3%A7%C3%A3o%22) ou [`<ligacao>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22liga%C3%A7%C3%A3o%22)

# Tradução em HTML
`<navegação>` é traduzido em HTML como [`<nav>`](https://dev.w3.org/html5/spec-LC/sections.html#the-nav-element)