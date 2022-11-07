Declara um campo pré-definido para a elaboração de um formulário, de modo com que renderize um campo mais organizado e estruturado para o usuário

# Atributos relacionados

* [`<campo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22campo%22)
* [`<área-texto>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22%C3%A1rea-texto%22)
* [`<botão>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22bot%C3%A3o%22)
* [`<seleção>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22sele%C3%A7%C3%A3o%22)
* [`<opção>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22op%C3%A7%C3%A3o%22)
* [`<campos>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22campos%22)
* [`<etiqueta>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22etiqueta%22)

# Exemplos

```xml
<formulário ação="/registrar.php" método="get">
  <etiqueta for="nome"> Nome Completo: </etiqueta>
  <campo tipo="texto" id="nome" />
  <etiqueta for="data-nasc"> Data de Nascimento: </etiqueta>
  <campo tipo="data" id="data" />
  <botão tipo="botão"> Registro </botão>
</formulário>
```

# Atributos 

* `ação` (ou `acao`): Especifica para qual endereço os dados serão enviados ao submeter o formulário;
* `aceita-codificação-texto` (ou `aceita-codificacao-texto`): Especifica a codificação padrão que será utilizada para o envio dos dados do formulário;
* `alvo`: Especifica onde serão renderizadas as informações dadas pelo usuário ao envio pro servidor;
* `autocompletar`: Especifica se o formulário terá a opção "Autocompletar" ligada ou não;
* `codificação` (ou `codificacao`): Especifica como os dados do formulário serão codificados ao enviar para o servidor (serve apenas para o método "POST");
* `método` (ou `metodo`): Especifica qual método HTTP será usado ao envio dos dados do usuário;
* `nome`: Especifica o nome do formulário;
* `não-validar` (ou `nao-validar`): Especifica que o formulário não será validado ao envio dos dados ao servidor;
* `relacionamento`: Especifica o relacionamento entre o recurso interligado e o documento atual;


# Tradução para HTML

`<formulário>` é traduzida para HTML como `<form>`