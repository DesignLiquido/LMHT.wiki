É utilizada para fazer uma citação curta dentro de um texto.

# Exemplo

```xml
<paragrafo> 
    Os meus objetivos são
    <aspas>Construir uma família, ter uma casa e ter um gato</aspas>,
    e espero que eu consiga realizar esses objetivos
</paragrafo>
```

```xml
<paragrafo> 
    De acordo com a Wikipédia, 
    <aspas citar="https://pt.wikipedia.org/wiki/Miss%C3%A3o_tripulada_a_Marte">o congresso dos Estados Unidos apoiou uma missão tripulada para a Lua, seguida pela exploração de um asteroide em 2025 e Marte na década de 2030.</aspas>.
</paragrafo>
```

# Atributos

* `citar`: ligação (URL) utilizada para a citação.

# Tradução para HTML

`<aspas>` é traduzido como [`<q>`](https://dev.w3.org/html5/spec-LC/text-level-semantics.html#the-q-element).