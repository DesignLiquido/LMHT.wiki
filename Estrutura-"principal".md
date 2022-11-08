Especifica o conteúdo principal do documento LMHT

O conteúdo inserido dentro desta estrutura deverá ser único ao documento, sendo assim não deverá ser repetido e/ou replicado através de outros documentos seja eles links de navegação, Informações de Copyright, Logotipos e formulários de pesquisa

**Importante:** Não pode existir mais de uma estrutura `<principal>` na página. Também não pode ser estrutura-filho das estruturas `<artigo>`, `<aparte>` ou `<navegacao>`

# Exemplos
````html
<principal>
  <titulo1> Frutas com a cor Vermelha</titulo1>
  <p> Maçã, Morango e Cereja são exemplos de frutas com a cor vermelha</p>

  <artigo>
    <titulo2> Maçã </titulo2>
    <p> A maçã é o pseudofruto pomáceo da macieira ( Malus domestica ), árvore da família Rosaceae. É um dos pseudofrutos de árvore mais cultivados, e o mais conhecido dos muitos membros do género Malus que são usados pelos seres humanos. Fonte: Wikipediqa </p>
  </artigo>
  
  <artigo>
    <titulo2> Morango </titulo2>
    <p> O morango é uma fruta vermelha, cuja origem é a Europa. Produzida pelo morangueiro, é um fruto rasteiro. Existem várias espécies de morango, sendo a fragaria a mais comum e cultivada em várias partes do mundo. É uma fruta pouco calórica, apresentando cerca de 32 kcal por 100 gramas de morango. Fonte: Wikipedia  </p>
  </artigo>

  <artigo>
    <titulo2> Cereja </titulo2>
    <p> As cerejas são frutos pequenos e arredondados que podem apresentar várias cores, sendo o vermelho a mais comum entre as variedades comestíveis. A cereja-doce, de polpa macia e suculenta, é servida ao natural, como sobremesa. Fonte: Wikipedia </p>
  </artigo>
</principal>
````

# Atributos
Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) de LMHT


# Tradução para HTML
`<principal>` é traduzido em HTML como [`<main>`](https://www.w3schools.com/tags/tag_main.asp)