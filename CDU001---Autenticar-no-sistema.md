## CdU001 - Autenticar no sistema
<p>

**Resumo:** Autenticar no sistema <br/>
**Tipo:** Concreto <br/>
**Atores:** Client

## Fluxo Principal de Eventos:
P1. O sistema exibe a tela de login [[IV003]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv003)
<br/>
P2. O usuário (client ou admin) preenche corretamente os campos de user e password no formulário disponível. [[FE_E1]](https://github.com/lrhernandes/tcc/wiki/CDU001---Autenticar-no-sistema/_edit#e1-erro-no-preenchimento-de-dados)
<br/>
P3. O usuário solicita enviar os dados do formulário para fazer login no sistema.
<br/>
P4. O sistema valida os dados de login e altera o estado do login do usuário para identificar o usuário como logado.
<br/>
P8. O caso de uso se encerra com a exibição da tela inicial do client. [[IV004]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv004)
<br/> 


## Fluxos de Exceção:  

<a name="e1"/>

### E1. Erro no preenchimento de dados
E1. 1. O sistema informa mensagem de erro no preenchimento de dados.
[[RNG001]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens/#rng001)
[[MSG001]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg001)
<br/>
</p>


