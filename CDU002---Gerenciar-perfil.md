## CdU001 - Gerenciar perfil
<p>

**Resumo:** Gerenciar perfil do client <br/>
**Tipo:** Concreto <br/>
**Atores:** Client

## Fluxo Principal de Eventos:
### P1. Cadastrar perfil
P1. 1. O sistema exibe a tela de cadastro de usuários
[[IV002]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv002).<br/>
P1. 2. O usuário preenche todos os campos de cadastro corretamente
[[FE01]](#e1-erro-no-preenchimento-de-dados).<br/>
P1. 3. O usuário solicita enviar os dados do formulário para fazer cadastro no sistema.<br/>
P1. 4. O sistema valida os dados de cadastro do usuário e o cadastra no banco de dados como um client.<br/>
P1. 5. O caso de uso se encerra com a exibição da tela inicial do client
[[IV004]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv004).<br/>

## Fluxos Alternativos:    
### A1. Editar perfil
A1. 1. O sistema exibe a tela de edição dos dados do client
[[IV009]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv009).<br/>
A1. 2. O client preenche corretamente os dados que deseja alterar no formulário de edição
[[FE01]](#e1-erro-no-preenchimento-de-dados).<br/>
A1. 3. O client solicita enviar o formulário para fazer alterações no cadastro.<br/>
A1. 4. O sistema valida os campos inseridos no formulário. <br/>
A1. 5. O sistema exibe mensagem de confirmação das alterações
[[MSG007]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg007).<br/>
A1. 6. O client confirma as alterações
[[FE02]](#e2-o-client-nega-as-alterações-para-edição-e-deleção-do-cadastro).<br/>
A1. 7. O sistema registra as alterações no banco de dados
[[MSG008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg007).<br/>
A1. 8. O caso de uso se encerra com a exibição da tela de edição dos dados do client
[[IV009]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv009).

### A2. Excluir perfil
A2. 1. O sistema exibe a tela de edição dos dados do client
[[IV009]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv009).<br/>
A2. 2. O client solicita deletar o perfil (desativar o cadastro).<br/>
A2. 3. O sistema exibe mensagem de confirmação das alterações
[[MSG007]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg007).<br/>
A2. 4. O client confirma as alterações [[FE02]](#E2-o-client-nega-as-alterações).<br/>
A2. 5. O sistema registra as alterações no banco de dados e desativa o perfil do client
[[MSG008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg008).<br/>
A2. 6. O caso de uso se encerra com a exibição da tela inicial dos usuários não autenticados
[[IV01]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv001).

## Fluxos de Exceção:  
### E1. Erro no preenchimento de dados
E1. 1. Caso o usuário insira dados não válidos nos campos de cadastro o sistema informa mensagem de erro no preenchimento de dados, as mensagens podendo ser relacionadas às seguintes e exceções capturadas:
* Relacionada ao não preenchimento de um campo obrigatório
[[RGN002]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn002)
[[MSG002]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg002).<br/>
* Relacionada à validade do e-mail informado
[[RGN003]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn003)
[[MSG003]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg003).<br/> 
* Relacionada à validade do número de WhatsApp informado
[[RGN004]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn004)
[[MSG004]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg004).<br/> 
* Relacionada à validade do número de RG informado
[[RGN005]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn005)
[[MSG005]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg005).<br/> 
* Relacionada à validade da senha informada
[[RGN006]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn006)
[[MSG006]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg006).<br/> 

### E2. O client nega as alterações (para edição e deleção do cadastro)
E2. 1. O sistema descarta as alterações propostas no formulário de edição de clients. <br/>
E2. 2. O sistema informa mensagem de descarte das alteraçõe
[[MSG008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg008).<br/>
E2. 3. O caso de uso se encerra com a exibição da tela de edição dos dados do client
[[IV009]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv009).


