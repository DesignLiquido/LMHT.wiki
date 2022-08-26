Declara um texto com a indicação de que foi inserido _a posteriori_ em um documento. Os navegadores geralmente aplicam o efeito de sublinhado no texto dentro dessa estrutura.

# Exemplos

```xml
<parágrafo> 
Minha comida favorita é <excluído>almôndegas</excluído> <inserido>lasanha</inserido>
</parágrafo>

```

# Atributos

* `citar`: especifica uma URL para um documento que justifica o motivo do texto ser inserido/modificado.
* `data`: especifica a data e horário em que o texto foi inserido.

# Tradução para HTML

`<inserido>` é traduzido em HTML como [`<ins>`](https://dev.w3.org/html5/spec-LC/edits.html#the-ins-element). 