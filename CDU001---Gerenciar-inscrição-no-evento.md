## CdU001 - Gerenciar inscrição no evento
<p>

**Resumo:** Gerenciar inscrição no evento <br/>
**Tipo:** Concreto <br/>
**Atores:** Atleta

## Fluxo Principal de Eventos:
P1. O sistema lista os eventos disponíveis. [[IV008]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/generic/eventos.html) [[FA_A2]](#a2-Cancelar-inscrição-em-evento) [[RNG006]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng006)
<br/>
P2. O usuário solicita o evento para realizar inscrição. [[IV008]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/generic/eventos.html) [[RNG006]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng006)
<br/>
P3. O sistema retorna a tela principal do evento selecionado. [[IV016]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/jop.html) [[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007)
<br/>
P4. O usuário solicita inscrever time no evento. [[IV016]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/jop.html)[[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007)
<br/>
P5. O sistema retorna a página do evento com o formulário de inscrição. [[IV015]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inscrever.html) [[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007)
<br/>
P6. O usuário preenche corretamente os campos solicitados. [[IV015]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inscrever.html) [[FE_E1]](#e1-erro-no-preenchimento-de-dados---nenhum-time-foi-selecionado)
[[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007)
<br/>
P7. O usuário solicita confirmar a inscrição. [[IV015]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inscrever.html) [[FA_A1]](#a1-Cancelar) [[RNG007]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng007) [[MSG001]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg001) 
<br/>
P7. O sistema inscreve o time no evento. (Inclui [CDU002 - Notificar organizadores](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/CDU002---Notificar-alteracoes))
<br/>
P8. O caso de uso se encerra com o retorno para visão geral do atleta. [[IV003]](https://eng-sw.github.io/es1-ds3-2019-engenheiros/prototipos/atleta/inicial.html) [[RNG005]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#rng005)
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


