Declara uma lista suspensa com no máximo 4 opções.

Esta estrutura é frequentemente utilizada para coletar as informações do usuário dentro da estrutura [formulário](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22formul%C3%A1rio%22).

# Exemplos

````
<seleção nome="carros" id="carros">
  <opção>Gol</opção>
  <opção>Corsa</opção>
  <opção>Porsche</opção>
</seleção>

````
# Atributos
* autofoco: Especifica que a lista suspensa será automaticamente focada assim que a página carregar
* desabilitado: Especifica que a lista suspensa estará desativada
* formulário: Especifica em qual formulário a lista suspensa estará relacionada
* múltiplo: Especifica que opções múltiplas poderão ser selecionadas dentro da lista suspensa
* nome: Declara um nome para a lista suspensa
* obrigatório: Especifica que será obrigatório a entrada de um usuário para que a seleção das opções da lista suspensa
* tamanho: Declara o número de opções visíveis dentro da lista suspensa

# Estruturas relacionadas
* opção;
* grupo-opções;

# Tradução em HTML
`<seleção>` é traduzida em HTML como `<select>`.