É utilizada para agrupar um grupo de estruturas `<opção>` ou `<opcao>` Dentro da estrutura `<formulário>`. 

Além de reunir, é utilizado para catalogar e organizar, para que o desenvolvedor tenha mais facilidade ao desenvolver a página, no caso de se utilizar listas longas ou opções com uma relação entre elas mesmas.

# Exemplo 
````
<etiqueta for="frutas"> Escolha uma fruta: </etiqueta>
  <selecao nome="frutas" id="frutas">
    <grupo-opcoes etiqueta="Frutas Vermelhas">
      <opcao valor="morango"> Morango </opcao>
      <opcao valor="cereja"> Cereja </opcao>
    </grupo-opcoes>
    <grupo-opcoes etiqueta="Frutas Amarelas">
      <opcao valor="banana"> Banana </opcao>
      <opcao valor="abacaxi"> Abacaxi </opcao>
    </grupo-opcoes>
  </seleção>
````

# Atributos
* `etiqueta`: Declara um texto para a estrutura
* `desabilitado`: Especifica que a estrutura estará desabilitada ao carregar a página

# Tradução para HTML
`<grupo-opções>`, `<grupo-opcoes>` e `<grupo-opçoes>` é traduzido em HTML para `<optgroup>`