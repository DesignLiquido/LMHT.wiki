Estabelece um relacionamento entre o documento atual e o conteúdo externo

É normalmente utilizada para adicionar a logotipo para a sua página LMHT, porém pode se utilizar de diversas maneiras, devido a sua ampla lista de atributos e sua alta compatibilidade



# Exemplos
````xml
<cabeca>
  <recurso rel="stylesheet" href="link1.lmht">
</cabeca>
````

# Atributos
* `href`: Especifica a localização do documento referenciado dentro da estrutura
* `midia`: Especifica em qual dispositivo o documento referenciado será renderizado
* `rel`: Especifica o tipo de relacionamento entre o documento atual e o documento referenciado. Veja abaixo a lista de argumentos para `rel` (Obrigatório)
* `tamanhos`: Especifica o tamanho do conteúdo linkado (somente para o argumento 'icon' para o atributo `rel`)
* `titulo`: Declara um titulo preferível ou um stylesheet alternativo
* `tipo` : Especifica o tipo de mídia do documento referenciado 
* `crossorigin`: _em breve_
* `hreflang` : Especifica o idioma do documento referenciado
* `referrerpolicy` : _em breve_

# Tradução para HTML
`<recurso>` é traduzido para HTML como [`<link>`](https://dev.w3.org/html5/spec-LC/semantics.html#the-link-element)