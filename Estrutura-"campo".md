A estrutura `<campo>` renderiza na página um campo de formulário, seja textos ou caracteres numéricos e especiais. 

Ela é a mais essencial quando se trata de um formulário, pois é através dela que os valores são inseridos pelo usuário e enviados para sistemas. Além disso, é adaptável a vários tipos de páginas.

# Exemplos

```xml
<título1>Insira uma data:</título1>
<campo tipo="date" />
```

# Atributos

* autocompletar;
* autofoco;
* selecionado;
* nome-diretório;
* formulário;
* altura;
* nome;
* obrigatório;
* tamanho; 
* fonte;
* tipo; 
* valor;
* largura;

# Tipos

```xml
<campo tipo="button" />
<campo tipo="checkbox" />
<campo tipo="color" />
<campo tipo="date" />
<campo tipo="datetime-local" />
<campo tipo="email" />
<campo tipo="file" />
<campo tipo="hidden" />
<campo tipo="image" />
<campo tipo="month" />
<campo tipo="number" />
<campo tipo="password" />
<campo tipo="radio" />
<campo tipo="range" />
<campo tipo="reset" />
<campo tipo="search" />
<campo tipo="submit" />
<campo tipo="tel" />
<campo tipo="text" /> (valor padrão)
<campo tipo="time" />
<campo tipo="url" />
<campo tipo="week" />
```

# Tradução para HTML

`<campo>` é traduzida como [`<input>`](https://dev.w3.org/html5/spec-LC/the-input-element.html#the-input-element).