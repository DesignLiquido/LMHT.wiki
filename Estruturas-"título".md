São utilizadas para definir os cabeçalhos da página, seguindo os seus respectivos tamanhos. Por padrão, todas elas já tem uma estilização padrão, no qual pode ser modificado através da estrutura `<estilo>`. 
Conforme a ordem crescente, o valor do tamanho padrão da estrutura renderizado no navegador diminui.

É utilizado para enfatizar um texto de acordo com o seu conteúdo, utilizando o tamanho como indicativo de relevância.
# Ordem padrão
* `<título1>` : Maior tamanho
* `<título2>` 
* `<título3>` : Tamanho médio
* `<título4>`
* `<título5>`
* `<título6>` : Menor tamanho

# Exemplos

````xml
<título1> Cabeçalho 1 </título1>
    <paragrafo> "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. 
    Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. </paragrafo>
<titulo2> Cabeçalho 2 </título2>
````

# Atributos

Todas as estruturas citadas acima possuem suporte aos atributos padrão do LMHT
# Tradução para HTML

`<título1>` , `<título2>`, `<título3>`, `<título4>`, `<título5>` e `<título6>` é traduzido em HTML para [``<h1>, <h2>, <h3>, <h4>, <h5>, <h6>``](https://dev.w3.org/html5/spec-LC/sections.html#the-h1-h2-h3-h4-h5-and-h6-elements)