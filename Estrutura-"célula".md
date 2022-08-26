A estrutura `<célula>` (ou `<celula>`) declara e/ou insere uma célula padrão dentro de uma `<tabela>`.

Dentro dessa `<tabela>`, poderá ser inserido dois formatos de `<célula>`:

* Célula de cabeçalho: detalha uma estrutura `<cabeça-tabela>`;
* Dados ou informação: detalha uma estrutura `<corpo-tabela>`.

Toda estrutura `<célula>` deve ter como estrutura mãe uma `<linha>`.

# Formas aceitas

* `<célula>`
* `<celula>`

# Exemplos

```xml
<tabela>
    <corpo-tabela>
        <linha>
            <célula>Celula 1</célula>
            <célula>Celula 2</célula>
        </linha>
        <linha>
            <célula>Celula 3</célula>
            <célula>Celula 4</célula>
        </linha>
    </corpo-tabela>
</tabela>
```

# Atributos

* `número-colunas` (ou `numero-colunas`): especifica o número de colunas que uma célula deve abranger.
* `número-linhas` (ou `numero-linhas`): especifica o número de linhas que uma célula deve abranger.
* `cabeçalhos` (ou `cabecalhos`): especifica uma ou mais células de cabeçalho às quais uma célula está relacionada.

# Tradução para HTML

`<célula>` é traduzido em HTML como [`<td>`](https://dev.w3.org/html5/spec-LC/tabular-data.html#the-td-element). 