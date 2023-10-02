É utilizada para especificar um termo que será melhor explicado posteriormente ou em seguida dentro do conteúdo da página. 
A estrutura mais próxima deverá conter a definição do conteúdo inserido dentro da estrutura `<definição>` 

Pode ser utilizada das seguintes maneiras:

1. Sem atributos

    ```xml
    <paragrafo>
        <definicao>Abacaxi</definicao> é uma fruta cujo nome começa com a letra A e tem a cor amarela
    </parágrafo>
    ```

2. Com o atributo `título` incluso

    ```xml
    <paragrafo>
        <definição título="abacaxi">Abacaxi</definição> é uma fruta cujo nome começa com a letra A e tem a cor amarela
    </paragrafo>
    ```

3. Com a estrutura `<abreviacao>` dentro da estrutura `<definicao>`

    ```xml
    <paragrafo> 
        <definicao> 
            <abreviacao título="abacaxi">Abacaxi </abreviação>
        </definicao> é uma fruta cujo nome começa com a letra A e tem a cor amarela
    </paragrafo>
    ```

4. Com um Id incluído dentro da própria estrutura. Desta maneira, deverá ser referida da seguinte maneira:

    ```xml
    <paragrafo> 
        <definição id="fruta-def"> Abacaxi</definição> é uma fruta cujo nome começa com a letra A e tem a cor amarela
    </paragrafo>

    <paragrafo> 
        Aprenda mais sobre <ligacao destino="#fruta-def"> agora
    </paragrafo>
    ```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do LMHT.

# Formas aceitas
* `<definicao>`
* `<definição>`

# Tradução para HTML

`<definição>` é traduzida em HTML como [`<dfn>`](https://dev.w3.org/html5/spec-LC/text-level-semantics.html#the-dfn-element).