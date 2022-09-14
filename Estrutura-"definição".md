É utilizada para especificar um termo que será melhor explicado posteriormente ou em seguida dentro do conteúdo da página. 
A estrutura mais próxima deverá conter a definição do conteúdo inserido dentro da estrutura `<definição>` 

Pode ser utilizada das seguintes maneiras:

```xml
<parágrafo>
    <definição>Abacaxi</definição> é uma fruta cujo nome começa com a letra A e tem a cor amarela
</parágrafo>
```

Com o atributo "título" incluso

```xml
<parágrafo>
    <definição título="abacaxi">Abacaxi</definição> é uma fruta cujo nome começa com a letra A e tem a cor amarela
</parágrafo>
```

Com a estrutura `<abreviação>` dentro da estrutura `<definição>`

```xml
<parágrafo> 
    <definição> 
        <abreviação título="abacaxi">Abacaxi </abreviação>
    </definição> é uma fruta cujo nome começa com a letra A e tem a cor amarela
</parágrafo>
```

Com um Id incluído dentro da própria estrutura. Desta maneira, deverá ser referida da seguinte maneira:

```xml
<parágrafo> 
    <definição id="fruta-def"> Abacaxi</definição> é uma fruta cujo nome começa com a letra A e tem a cor amarela
</parágrafo>

<parágrafo> 
    Aprenda mais sobre <ligação destino="#fruta-def"> agora
</parágrafo>
```

# Atributos

Suporta todos os atributos globais do LMHT.

# Tradução para HTML

`<definição>` é traduzida em HTML como `<dfn>`.