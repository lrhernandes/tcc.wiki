## CdU001 - Autenticar no sistema
<p>

**Resumo:** Autenticar no sistema <br/>
**Tipo:** Concreto <br/>
**Atores:** Client

## Fluxo Principal de Eventos:
### P1. Autenticar
P1. 1. O sistema exibe a tela de login [[IV003]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv003)
<br/>
P1. 2. O usuário (client) preenche corretamente os campos de user e password no formulário disponível. [[FE01]](#e1-erro-no-preenchimento-de-dados)
<br/>
P1. 3. O usuário solicita enviar os dados do formulário para fazer login no sistema.
<br/>
P1. 4. O sistema valida os dados de login e altera o estado do login do usuário para identificar o usuário como logado.
<br/>
P1. 5. O caso de uso se encerra com a exibição da tela inicial do client. [[IV004]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv004)
<br/> 


## Fluxos de Exceção:  
### E1. Erro no preenchimento de dados
E1. 1. O sistema informa mensagem de erro no preenchimento de dados.
[[RGN001]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens/#rng001)
[[MSG001]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg001)


