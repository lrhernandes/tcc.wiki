# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio

### RNG001  
Caso novo time seja inscrito em um evento será exibida a mensagem de confirmação [[MSG001]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg001) informando o sucesso na inscrição. 

### RNG002  
Caso um time solicite o cancelamento de inscrição será exposta a mensagem [[MSG002]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg002) solicitando a confirmação deste cancelamento a fim de não gerar possíveis conflitos. 

### RNG003  
Caso o cancelamento da inscrição seja efetivado, será exibida a mensagem [[MSG003]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg003) informando o sucesso no cancelamento.

### RNG004  
Caso haja erro na inscrição de times devido à falta de time, será exibida a mensagem de alerta [[MSG004]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg004) contendo a informação falta de um time para ser selecionado,

### RNG005  
Na tela de visão geral, o título da tela “Visão Geral” é visualizado logo abaixo do cabeçalho e centralizado. Abaixo do título e alinhado à esquerda, serão expostos os botões “Visão Geral”, “Times” e “Eventos” que realizarão, respectivamente, as seguintes funções ao serem selecionados: redirecionar o usuário para a tela de visão geral, redirecionar o usuário para tela de times e redirecionar o usuário para tela de eventos. O botão selecionado pelo usuário mostrará destaque (cor diferente dos demais) para assim, possibilitar a identificação do usuário sobre sua localização no site. Adjacente aos botões haverá uma caixa de texto com a palavra “Pesquisar”, onde será possível realizar uma busca por times ou eventos. Abaixo e alinhado à esquerda, haverá um botão denominado “+ Cadastrar novo time”, que ao selecionado, deverá redirecionar o usuário para tela de cadastrar times. Na linha seguinte deverá ser exibido o título denominado “Meus Times” alinhado à esquerda
e logo abaixo, no mesmo alinhamento, será exposta uma imagem previamente definida pelo usuário para cada time cadastrado.
Na seção seguinte, logo acima do rodapé, é observado o título “Eventos Inscritos”, e logo abaixo, alinhado à esquerda, será exibida uma imagem para cada evento em que algum dos times está inscrito. A página não deverá possuir limite para rolagem do scroll, até o fim da página.  <br/>

### RNG006  
Na tela de eventos o título da tela “Eventos” deverá ser exibido logo abaixo do cabeçalho e centralizado. Abaixo do título e alinhado à esquerda deverão ser exibidos os botões “Visão Geral”, “Times” e “Eventos” que realizarão, respectivamente, as seguintes funções: redirecionar o usuário para a tela de visão geral, redirecionar o usuário para tela de times, redirecionar o usuário para tela de eventos. O botão selecionado pelo usuário deverá ficar em destaque( em uma cor diferente dos demais) para assim, ser possível que o usuário identifique em qual tela está). Ao lado dos botões deverá haver uma caixa de texto com a palavra “Pesquisar”, onde deverá ser possível realizar uma busca por times ou eventos. Na linha seguinte deverá ser exibido o título “Eventos Cadastrados” alinhado à esquerda e logo abaixo, justificado, deverá haver uma imagem para cada evento cadastrado, ocupando quantas linhas forem necessárias, que ao serem selecionadas redirecionaram o usuário para a página do evento selecionado. A página não deverá possuir limite para rolagem do Scroll.
 <br/>

### RNG007  
Na tela de eventos o título da tela “Eventos” deverá ser exibido logo abaixo do cabeçalho e centralizado. Abaixo do título e alinhado à esquerda deverão ser exibidos os botões “Visão Geral”, “Times” e “Eventos” que realizarão, respectivamente, as seguintes funções: redirecionar o usuário para a tela de visão geral, redirecionar o usuário para tela de times, redirecionar o usuário para tela de eventos. O botão selecionado pelo usuário deverá ficar em destaque( em uma cor diferente dos demais) para assim, ser possível que o usuário identifique em qual tela está). Ao lado dos botões deverá haver uma caixa de texto com a  palavra “Pesquisar”, onde deverá ser possível realizar uma busca por times ou eventos. 

Caso o usuário não esteja inscrito no evento em que o mesmo selecionou para chegar à página, será exibido, alinhado à esquerda, o nome do evento, acima da frase “Inscrever Time.” Desta forma, abaixo, haverá a descrição resumida do evento, sucedendo a sua modalidade, local, data, horário e prazo de inscrição. À direita de tais informações, observa-se uma foto do evento previamente definida pelo organizador do mesmo. Abaixo das suas características, aplica-se o formulário de inscrição, em que o usuário seleciona o time a ser inscrito através de uma caixa selecionável e tem a opção de enviar um email para os organizadores através de uma caixa de texto abaixo do mesmo. Logo após, haverão dois botões, sendo respectivamente descritos por Inscrever Time e Cancelar. Ao selecionar inscrever time, o sistema inscreve o time no evento exibindo a [[MSG001]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg001) . Ao selecionar Cancelar, volta para o topo da tela sem as modificações feitas. 

Caso o usuário, ao chegar na página, já tenha inscrito seu time, abaixo do segundo cabeçalho haverá a frase “Você já está inscrito neste evento!”. Caso o mesmo queira desfazer sua inscrição, sucedendo a frase acima haverá um botão vermelho alinhado à esquerda com denominado “Cancelar Inscrição”, que irá mostrar a mensagem padrão [[MSG002]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg002) para ter a certeza do que o usuário quer, seguida pela [[MSG003]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg003) de confirmação de cancelamento. 
Caso a [[MSG002]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/regras_mensagens#msg002) confirme que o usuário não quer cancelar a sua inscrição, o sistema irá retornar a página anterior. <br/>


### RNG008  
Padrão de envio de emails. Citado em [[CDU003]](https://github.com/eng-sw/es1-ds3-2019-engenheiros/wiki/CDU003---Notificar-organizadores). O envio de e-mail padrão caracteriza-se pela condição de alteração de dados do jogador, cancelamento de time em inscrição de evento e inscrição de time em evento. Sendo assim, são enviadas as respectivas mensagens:
<p>“Caro organizador do torneio {Nome do Evento},
O time {nome do time} alterou os dados do jogador {Nome do Jogador}. Tais mudanças seguem neste e-mail. <br/>
{Mudança feita}

Equipe ActionEvents”
<p>“Caro organizador do torneio {Nome do Evento}<br/>
O time {nome do time} cancelou a sua inscrição no seu evento. 

Equipe ActionEvents”
<p>“Caro organizador do torneio {Nome do Evento}<br/>
O time {nome do time} se inscreveu no seu evento! Seus dados aparecerão na página de times cadastrados. 

Equipe ActionEvents”

<p>Os e-mails deverão ser enviados automaticamente logo após o as alterações feitas no sistema, assim encaminhando as devidas mensagens ao(s) organizador(es) do evento. 
 <br/>

***

## 2. Mensagens do Sistema   

### MSG001:
**Tipo:** Informação  <br/>
Exibir mensagem: "O foi inscrito em no evento com sucesso!". [[RNG001]](#RNG001)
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

