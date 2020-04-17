# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio

### RGN001  
Caso o nome de usuário ou senha de um usuário (client ou admin) esteja incorreto, ao logar no sistema, será exibido a mensagem de erro [[MSG001]](#msg001) informando o erro no login. 

### RGN002  
Caso algum campo obrigatório do cadastro de clients não esteja preenchido no envio do formulário o sistema exibe a mensagem de erro [[MSG002]](#msg002) informando o erro no cadastro. Os campos do cadastro de clients são: nome de usuário*, nome*, sobrenome*, RG*, email*, senha*, UF*, cidade*, rua*, número da casa*, número de WhatsApp* e data de nascimento*.

### RGN003
Caso o e-mail inserido no formulário de cadastro de clients não seja válido o sistema exibe a mensagem de erro [[MSG003]](#msg003) informando o erro no cadastro. Para um e-mail ser considerado válido o endereço de e-mail deve seguir as seguintes definições:
* Não possuir espaços;
* Possuir o @;
* Possuir algum caracter após o @;
* Possuir algum caracter antes do @;
* Possuir pelo menos um ponto após o caracter depois do @;
* Possuir algum caracter após o ponto.

### RGN004
Caso o número de WhatsApp inserido no formuláiro de cadastro de clients não conter exatamente 11 dígitos numéricos o sistema exibirá a mensagem [[MSG004]](#msg004) informando o erro no cadastro.

### RGN005
Caso o RG inserido no formuláiro de cadastro de clients não contenha exatamente 9 dígitos numéricos o sistema exibirá a mensagem [[MSG005]](#msg005) informando o erro no cadastro.

### RGN006
Caso a senha inserida no formulário de cadastro de clients não seja válida o sistema exibirá a mensagem [[MSG006]](#msg006) informando o erro no cadastro. Para uma senha ser válida ela deve seguir as seguintes definições:
* Ter no mínimo 6 e no máximo 15 caracteres.

### RGN007
Caso seja solicitado entrar em contato com o doador, a partir da tela de um anúncio, o adotante será redirecionado à uma conversa (por WhatsApp ou e-mail, conforme for solicitado) que tenha a seguinte mensagem prévia para ser enviada ao doador: 
> Olá! Tenho interesse no seu anúncio "Nome do anúncio", publicado no site GetPet. Podemos conversar?

[[CDU003 - Contatar doador]](https://github.com/lrhernandes/tcc/wiki/CDU003---Contatar-doador)

### RGN008
A adoção de animais é registrada em uma tabela no banco de dados que relaciona o anúncio, o doador e o adotante. Após a adoção o anúncio não está mais disponível para adoção, edição ou visualização, mas ele não é excluído da base de dados por um prazo de 90 dias. Após esse prazo o anúncio é deletado das bases, mas o registro da adoção não, mantendo a reação de doador e adotante. O registro da adoção contém:
* identificador próprio
* identificador do doador
* identificador do adotante
* identificador do anúncio
* data do registro de adoção

### RGN009 
Caso algum campo obrigatório do cadastro de anúncios não esteja preenchido no envio do formulário o sistema exibe a mensagem de erro [[MSG002]](#msg002) informando o erro no cadastro. Os campos do cadastro de anúncios são: nome*, descrição*, tipo*, sexo*, idade*, saúde*, temperamento, adoção conjunta*, cidade*, rua*, uf*, número da casa* e fotos dos bichinhos.

### RGN010
Caso algum campo obrigatório do cadastro de anúncios não esteja preenchido no envio do formulário o sistema exibe a mensagem de erro [[MSG002]](#msg002) informando o erro no cadastro. Os campos do cadastro de anúncios são: nome*, descrição*, tipo*, sexo*, idade*, saúde*, temperamento, adoção conjunta*, cidade*, rua*, uf*, número da casa* e fotos dos bichinhos.

### RGN011
Sempre que o usuário tenta realizar alguma alteração em algum cadastro a mensagem [[MSG007]](#msg007) é exibida.

### RGN012
Sempre que o usuário descarta o envio de formulários de alteração de cadastros a mensagem [[MSG009]](#msg009) é exibida.

### RGN013
Sempre que o usuário confirma o envio de formulários de alteração de cadastros a mensagem [[MSG008]](#msg008) é exibida.
 
***

## 2. Mensagens do Sistema   

### MSG001:
**Tipo:** Erro  <br/>
Exibir mensagem: "Nome de usuário ou senha incorretos. Por favor tente outra vez.". [[RGN001]](#rgn001)
<br/>

### MSG002:
**Tipo:** Erro  <br/>
Exibir mensagem: "Os campos marcados com * devem ser preenchidos.". [[RGN002]](#rgn002)
<br/>

### MSG003:
**Tipo:** Erro  <br/>
Exibir mensagem: "Insira um e-mail válido para cadastrar-se.". [[RGN003]](#rgn003)
<br/>

### MSG004:
**Tipo:** Erro  <br/>
Exibir mensagem: "Insira um número de WhatsApp válido para cadastrar-se. Somente 11 dígitos numéricos nesse campo.". [[RGN004]](#rgn004)
<br/>

### MSG005:
**Tipo:** Erro  <br/>
Exibir mensagem: "Insira um número de RG válido para cadastrar-se. Somente 9 dígitos numéricos nesse campo.". [[RGN005]](#rgn005)
<br/>

### MSG006:
**Tipo:** Erro  <br/>
Exibir mensagem: "Insira uma senha válida que tenha de 6 a 15 caracteres.". [[RGN006]](#rgn006)
<br/>

### MSG007:
**Tipo:** Confirmação  <br/>
Exibir mensagem: "Confirmar alteração do registro? [Sim] [Cancelar]" [[RGN011]](#rgn011).
<br/>

### MSG008:
**Tipo:** Informação  <br/>
Exibir mensagem: "Alterações salvas com sucesso!" [[RGN013]](#rgn013).
<br/>

### MSG009:
**Tipo:** Informação  <br/>
Exibir mensagem: "Alterações descartadas!" [[RGN012]](#rgn012).
<br/>
