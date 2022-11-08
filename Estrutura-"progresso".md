Representa o progresso alcançado de uma tarefa, porém não especificando quanto que resta para ser concluída.

Lembre-se sempre de adicionar a estrutura `<etiqueta>` para mais práticas de acessibilidade

# Exemplos
````xml
<etiqueta para="status"> Status de download: </etiqueta>
<progresso id="status" valor="50" maximo="100%"> 50% </progresso>
````
# Atributos
* `maximo`: Especifica quanto que a tarefa requer como total pra ser concluída. O valor padrão é 1
* `valor`: Especifica o quanto da tarefa foi concluída
# Tradução para HTML
`<progresso>` é traduzido para HTML como [`<progress>`](https://dev.w3.org/html5/spec-LC/the-button-element.html#the-progress-element)