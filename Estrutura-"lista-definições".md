Representa uma lista associativa consistindo de zero ou mais  listas descritivas. Cada lista consiste de um ou mais estruturas `<termo>` seguindo por um ou mais estruturas `<lista-definições/definição>`

Deverá declarar somente uma estrutura `<termo>` para cada nome

Listas descritivas podem conter termos e definições, tópicos e valores, perguntas e respostas ou qualquer outro formato de lista descritiva

# Exemplo
````xml
<lista-definicoes>
     <lista-definicoes/definicao> Item A </lista-definicoes/definicao>
     <lista-definicoes/definicao> Item B </lista-definicoes/definicao>
     <lista-definicoes/definicao> Item C </lista-definicoes/definicao>
</lista-definicoes>

````

# Formas aceitas
* `<lista-definições>`
* `<lista-definiçoes>`
* `<lista-definicoes>`

# Atributos
* Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) de LMHT

# Estruturas relacionadas
* [`<lista-definições/definição>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22lista-defini%C3%A7%C3%B5es-defini%C3%A7%C3%A3o%22)

# Tradução para HTML
`<lista-definições>` é traduzida para HTML como [`<dl>`](https://dev.w3.org/html5/spec-LC/grouping-content.html#the-dl-element)