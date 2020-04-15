## CdU005 - Gerenciar Anúncios
<p>

**Resumo:** Gerenciar anúncios<br/>
**Tipo:** Concreto <br/>
**Atores:** Client

## Fluxo Principal de Eventos:
### P1. Cadastrar anúncios
P1. 1. O sistema exibe a tela de cadastro de anúncios
[[IV005]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv005).<br/>
P1. 2. O usuário preenche todos os campos de cadastro corretamente
[[FE01]](#e1-erro-no-preenchimento-de-dados).<br/>
P1. 3. O usuário solicita enviar os dados do formulário para fazer cadastro no sistema.<br/>
P1. 4. O sistema valida os dados de cadastro do anúncio e o cadastra no banco de dados.<br/>
P1. 5. O caso de uso se encerra com a exibição da tela inicial do client
[[IV004]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv004).<br/>

## Fluxos Alternativos:    
### A1. Editar anúncio
A1. 1. O sistema exibe a tela de edição dos dados do anúncio
[[IV006]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv006).<br/>
A1. 2. O client preenche corretamente os dados que deseja alterar no formulário de edição
[[FE01]](#e1-erro-no-preenchimento-de-dados).<br/>
A1. 3. O client solicita enviar o formulário para fazer alterações no anúncio.<br/>
A1. 4. O sistema valida os campos inseridos no formulário. <br/>
A1. 5. O sistema exibe mensagem de confirmação das alterações
[[MSG007]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg007).<br/>
A1. 6. O client confirma as alterações
[[FE02]](#E2-o-client-nega-as-alterações).<br/>
A1. 7. O sistema registra as alterações no banco de dados
[[MSG008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg007).<br/>
A1. 8. O caso de uso se encerra com a exibição da tela de edição dos dados do anúncio
[[IV006]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv006).

### A2. Excluir perfil
A2. 1. O sistema exibe a tela de edição dos dados do anúncio
[[IV006]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv006).<br/>
A2. 2. O client solicita deletar o anúncio. <br/>
A2. 3. O sistema exibe mensagem de confirmação das alterações
[[MSG007]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg007).<br/>
A2. 4. O client confirma as alterações no anúncio[[FE02]](#E2-o-client-nega-as-alterações).<br/>
A2. 5. O sistema registra as alterações no banco de dados e deleta o anúncio do seu registro
[[MSG008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg008).<br/>
A2. 6. O caso de uso se encerra com a exibição de anúncios do client
[[IV08]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv008).

## Fluxos de Exceção:  
### E1. Erro no preenchimento de dados
E1. 1. Caso o usuário insira dados não válidos nos campos de cadastro o sistema informa mensagem de erro no preenchimento de dados, as mensagens podendo ser relacionadas às seguintes e exceções capturadas:
* Relacionada ao não preenchimento de um campo obrigatório
[[RGN009]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn009)
[[MSG002]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg002).<br/>

E1. 2. O fluxo de exceção encerra retornando para a o fluxo pai (fluxo principal ou alternativos).

### E2. O client nega as alterações (para edição e deleção do cadastro)
E2. 1. O sistema descarta as alterações propostas no formulário de edição de clients. <br/>
E2. 2. O sistema informa mensagem de descarte das alterações [[MSG008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg008).<br/>
E2. 3. O caso de uso se encerra com a exibição da tela de edição dos dados do anúncio [[IV009]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv009).


