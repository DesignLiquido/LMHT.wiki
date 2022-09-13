Declara um campo pré-definido para a elaboração de um formulário, de modo com que renderize um campo mais organizado e estruturado para o usuário

# Atributos relacionados

* campo
* área-texto
* botão
* seleção
* opção
* campos
* etiqueta

# Exemplos

````
<formulário ação="/registrar.php" método="get">
  <campo for="rnome"> Nome Completo: </campo>
  <entrada tipo="texto" id="nome"> </entrada>
  <campo for="data-nasc"> CPF: </campo>
  <entrada tipo="data" id="data"> </entrada>
  <botão tipo="botão"> Registro </botão>
</formulário>
````
# Atributos 
* accept_charset: Especifica a codificação padrão que será utilizada para o envio dos dados do formulário;
* ação: Especifica em qual endereço os dados serão enviados ao terminar o formulário;
* autocompletar: Especifica se o formulário terá a opção "Autocompletar" ligada ou não;
* enctype: Especifica como os dados do formulário serão codificados ao enviar para o servidor (serve apenas para o método "POST");
* método: Especifica qual método HTTP será usado ao envio dos dados do usuário;
* nome: Especifica o nome do formulário;
* semvalidar: Especifica que o formulário não será validado ao envio dos dados ao servidor;
* rel: Especifica o relacionamento entre o recurso linkado e o documento atual;
* alvo: Especifica onde serão renderizadas as informações dadas pelo usuário ao envio pro servidor;

# Tradução para HTML
`<formulário>` é traduzida para HTML como `<form>`