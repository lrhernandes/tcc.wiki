## CdU001 - Autenticar no sistema
<p>

**Resumo:** Autenticar no sistema <br/>
**Tipo:** Concreto <br/>
**Atores:** Client ou Admin

## Fluxo Principal de Eventos:
P1. O sistema exibe a tela de login [[IV003]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv003)
<br/>
P2. O usuário (client ou admin) preenche corretamente os campos de user e password no formulário disponível. (ALT)
<br/>
P3. O usuário solicita enviar os dados do formulário para fazer login no sistema.
<br/>
P4. O sistema valida os dados de login e altera o estado do login do usuário para identificar o usuário como logado.
<br/>
P8. O caso de uso se encerra com a exibição da tela inicial do usuário (client ou admin). [[IV003]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inicial.html) [[RNG005]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng005)
<br/> 

## Fluxos Alternativos:  

<a name="a1"/>    

### A1. Cancelar
A1. 1. O usuário solicita cancelar a inscrição. [[IV015]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inscrever.html)
[[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007)
<br/>
A1. 2 O sistema exibe mensagem de confirmação padrão. [[MSG002]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg002) <br/> 
A2. 3. O sistema cancela a operação e retorna para a página anterior. [[IV016]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/jop.html)
[[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007)
<br/>
  
### A2. Cancelar inscrição em evento
A2. 1. O sistema lista os eventos que o atleta possui times cadastrados. [[IV003]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inicial.html) [[RNG005]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng005)
<br/> 
A2. 2. O usuário solicita o evento para cancelar a inscrição. [[IV003]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inicial.html) [[RNG005]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng005)
<br/> 
A2. 3. O sistema retorna a página principal do evento solicitado. [[IV006]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/jedsCad.html) [[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007)
<br/> 
A2. 4. O usuário solicita cancelar inscrição no evento. [[IV006]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/jedsCad.html) [[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007)
<br/> 
A2. 5. O sistema exibe mensagem de confirmação padrão. [[MSG002]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg002)<br/> 
A2. 6. O sistema cancela a inscrição do time no evento. (Inclui [CDU002 - Notificar organizadores](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/CDU002---Notificar-alteracoes)) [[MSG003]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg003) <br/> 
A2. 7.  O caso de uso se encerra com o retorno para visão geral do atleta. [[IV003]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inicial.html) [[RNG005]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng005)
<br/>  


## Fluxos de Exceção:  

<a name="e1"/>

### E1. Erro no preenchimento de dados - nenhum time foi selecionado
E1. 1. O sistema informa mensagem de erro no preenchimento de dados. [[MSG004]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg004)<br/>
</p>


