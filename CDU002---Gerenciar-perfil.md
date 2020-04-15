## CdU001 - Gerenciar perfil
<p>

**Resumo:** Gerenciar perfil do client <br/>
**Tipo:** Concreto <br/>
**Atores:** Client

## Fluxo Principal de Eventos:
P1. O sistema exibe a tela de cadastro de usuários. [[IV002]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv002)
<br/>
P2. O usuário preenche todos os campos de cadastro corretamente. [[FE01]](#e1-erro-no-preenchimento-de-dados)
<br/>
P3. O usuário solicita enviar os dados do formulário para fazer cadastro no sistema.
<br/>
P4. O sistema valida os dados de cadastro do usuário e o cadastra no banco de dados como um client.
<br/>
P8. O caso de uso se encerra com a exibição da tela inicial do client. [[IV004]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv004)
<br/>

## Fluxos Alternativos:    
### A1. 

## Fluxos de Exceção:  
### E1. Erro no preenchimento de dados
E1. 1. Caso o usuário insira dados não válidos nos campos de cadastro o sistema informa mensagem de erro no preenchimento de dados, as mensagens podendo ser relacionadas às seguintes e exceções capturadas:
* Relacionada ao não preenchimento de um campo obrigatório
[[RGN002]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rng002)
[[MSG002]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg002).<br/>
* Relacionada à validade do e-mail informado
[[RGN003]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rng003)
[[MSG003]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg003).<br/> 
* Relacionada à validade do número de WhatsApp informado
[[RGN004]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rng004)
[[MSG004]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg004).<br/> 
* Relacionada à validade do número de RG informado
[[RGN005]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rng005)
[[MSG005]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg005).<br/> 
* Relacionada à validade da senha informada
[[RGN006]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rng006)
[[MSG006]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg006).<br/> 


