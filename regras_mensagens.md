# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio

### RNG001  
Caso o nome de usuário ou senha de um usuário (client ou admin) esteja incorreto, ao logar no sistema, será exibido a mensagem de erro [[MSG001]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens/_edit#msg001) informando o erro no login. 

### RNG002  
Caso um time solicite o cancelamento de inscrição será exposta a mensagem [[MSG002]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg002) solicitando a confirmação deste cancelamento a fim de não gerar possíveis conflitos. 

***

## 2. Mensagens do Sistema   

### MSG001:
**Tipo:** Erro  <br/>
Exibir mensagem: "Nome de usuário ou senha incorretos. Por favor tente outra vez.". [[RNG001]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens/_edit#rng001)
<br/>

### MSG002:  
**Tipo:** Confirmação  <br/>
Exibir mensagem: "Tem certeza que deseja cancelar a inscrição no evento?". [[RNG002]](#RNG002) 
<br/>

### MSG003:
**Tipo:** Informação  <br/>
Exibir mensagem: "Inscrição de cancelada com sucesso!". [[RNG003]](#RNG003)
<br/>

### MSG004:
**Tipo:** Erro <br/>
Exibir mensagem: "Não foi possível realizar a inscrição no evento, pois é necessário selecionar um time. Caso não possua nenhum time inscrito, realize o cadastro do seu primeiro time no botão "Cadastrar novo time" na visão geral.". [[RNG004]](#RNG004)
<br/>

