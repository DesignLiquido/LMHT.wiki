São utilizadas para definir os cabeçalhos da página, seguindo os seus respectivos tamanhos. Por padrão, todas elas já tem uma estilização padrão, no qual pode ser modificado através da estrutura `<estilo>`. 
Conforme a ordem crescente, o valor do tamanho padrão da estrutura renderizado no navegador diminui.

É utilizado para enfatizar um texto de acordo com o seu conteúdo, utilizando o tamanho como indicativo de relevância.
# Ordem padrão
* `<texto1>` : Maior tamanho
* `<texto2>` 
* `<texto3>` : Tamanho médio
* `<texto4>`
* `<texto5>`
* `<texto6>` : Menor tamanho

# Exemplos

````
<texto1> Cabeçalho 1 </texto1>
<parágrafo> "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. 
Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. </parágrafo>
<texto2> Cabeçalho 2 </texto2>
````

# Atributos

Todas as estruturas citadas acima possuem suporte aos atributos padrão do LMHT
# Tradução para HTML

`<texto1>` , `<texto2>`, `<texto3>`, `<texto4>`, `<texto5>` e `<texto6>` é traduzido em HTML para ``<h1>, <h2>, <h3>, <h4>, <h5>, <h6>``