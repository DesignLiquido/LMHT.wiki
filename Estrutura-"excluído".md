Declara um texto traçado dentro da página, indicando que o seu conteúdo fôra deletado na página e/ou substituído por outro

Ao utilizar essa estrutura, é opcional a inserção da estrutura `<inserido>` para indicar o conteúdo a ser destacado como novo

# Exemplo
````xml
<paragrafo> Eu gosto de <excluido> Maçã </excluido> <inserido> Banana </inserido>

````

# Atributos

* `cite`: Especifica a URL para o documento que explica o motivo da remoção/alteração do texto
* `data`: Especifica a data e o horário no qual o texto foi removido/alterado

# Estruturas relacionadas
* [`<paragrafo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22paragrafo%22),[`<parágrafo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22paragrafo%22)
* [`<inserido>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22inserido%22)
* `<item-lista>`

# Tradução para HTML
`<excluido>` é traduzido em HTML como [`<del>`](<https://dev.w3.org/html5/spec-LC/edits.html#the-del-element>)