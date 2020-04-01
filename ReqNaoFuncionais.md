# Requisitos Não Funcionais

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|-----------|---------|-------
||1.0|||

## Usabilidade  
<sub> _Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._ </sub>  
* RNF001. O sistema deverá funcionar de forma responsiva.
* RNF002. Sua interface deverá ser simples e intuitiva, de forma a facilitar as atividades do usuário e demandar do menor tempo possível de aprendizado.
* RNF003. O sistema utilizará no máximo 4 ações do usuário para concluir alguma atividade e suas telas padronizadas seguindo fluxo lógico.
* RNF004. As cores do site fluirão entre branco, cinza e preto. Terá imagens fixadas em alguns trechos e a fonte principal usada será Lato 18px.
* RNF005. O sistema de organização de torneios amadores será construído para rodar em ambiente web.
* RNF006. Plataforma disponível em português. 

## Confiabilidade
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade,  frequência de falhas e recuperação._ </sub>  
* RNF007. O site deverá impedir que a senha do usuário seja de fácil acesso, solicitando uma senha com ao menos 6 caracteres, e no mínimo um número e uma letra.
* RNF008. O sistema deverá exigir que todos as informações necessárias para o cadastro dos usuários (nome completo, email, senha e tipo de cadastro: atleta ou organizador) sejam válidos, assim como assegurar que o mesmo aceite as definições de privacidade.
* RNF009. Caso um usuário não autenticado tente realizar a inscrição em algum torneio o sistema deverá exibir a tela de login e continuar na página do evento após a confirmação autenticidade do usuário. 
* RNF010. Após falhas, o sistema deve reiniciar o site em um tempo máximo de 30 segundos. 
* RNF011. O site deve obter aplicações que evitem erros de construção.
* RNF012. A base de dados deverá ser protegida e permitir acesso apenas de usuários autorizados.
* RNF013. O sistema deve manter o registo de mensagens trocadas entre os organizadores e atletas capitães até 48h após o término do evento. 
* RNF014. Caso exista a necessidade do pagamento de algum valor de inscrição, a inscrição do time só será efetivada após a confirmação do pagamento pelo organizador, adicionando o time na lista de times do evento, disponível na tela do evento.


## Performance  
<sub> _Defina aqui questões de performance como o tempo de resposta, vazão de informação, capacidade e tempos para iniciação e finalização do sistema._ </sub>  
* RNF015. O sistema deverá responder com um tempo máximo de 15 segundos para as solicitações gerais e de 30 para inicialização da plataforma.
* RNF016. O sistema de login deverá verificar os dados do banco de dados em até 10 segundos.
* RNF017. O sistema deve logar em no máximo 15 segundos.

## Suportabilidade
<sub> _Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção._ </sub>  
* RNF018. O sistema estará disponível para máquinas com capacidade de processamento web.
* RNF019. O monitoramento de desempenho da plataforma será feito diariamente, atentando-se a dados de utilização, armazenamento e análise de banco de dados, a fim de garantir a disponibilidade e eficiência máxima.
* RNF020. O sistema seguirá o padrão FMEA (Análise dos modos e efeitos de falha) para a identificação de perigos e falhas.
* RNF021. Uma manutenção semestral será feita com o objetivo de corrigir bugs, possíveis erros de implementação, além de atualizar o sistema com o objetivo de trazer maior conforto para os usuários.
* RNF022. O sistema de envio de imagens deve suportar arquivos de até 20MB.

## Interfaces com Usuário
<sub> _Defina aqui os requisitos referentes a interface com o usuário. Considere as demandas do cliente quanto ao padrão visual a ser adotado através da definição de estilo, cores, grau de interação, etc._ </sub>  
* RNF023. A aplicação possuirá aspecto visual minimalista, contando com cores claras e botões intuitivos. A familiaridade do usuário com a aplicação deverá ser explorada com recursos gráficos como setas e ícones lúdicos.
* RNF024. Seu uso deverá ser facilitado e seguir padrões nas respostas às solicitações, causando uma surpresa mínima aos usuários. A facilidade na recuperação de passos anteriores (voltar a página e cancelar ações) é obrigatória, bem como a confirmação de ações destrutivas, como a exclusão de times e eventos.

## Padrão de Navegação e Leiaute
<sub> _Defina aqui como as grandes áreas do sistema devem se relacionar e se agrupar._ </sub>  
* RNF025. Uma barra de navegação permitirá o administrador pesquisar os eventos criados por ele. 
* RNF026. Os eventos deverão ser exibidos em forma de grade, contendo o nome, modalidade e data do evento esportivo.
* RNF027. A tela de visualização do item deverá exibir suas opções de gerenciamento do evento, como adicionar e remover times, alterar data e horário. Caso algum dado deste tipo seja alterado, uma mensagem deverá ser enviada no canal de comunicação direta com os times, assim como pelo email do atleta capitão.
* RNF028. O rodapé seguirá o mesmo padrão em todas as telas, apresentando dados de copyright, contato, desenvolvimento, privacidade, organização e ícones para mídias digitais. A barra de navegação estará disponível em todas as telas.
* RNF029. O template HTML, CSS e JS Spatial, disponível no site Templated, será adotado à aplicação.

## Consistência das Interfaces com Usuário
<sub> _Defina aqui como habilitar os usuários a predizer o que irá acontecer através da definição de controle de navegação, tamanhos e formatos das telas, locais para entrada e apresentação de dados, etc._ </sub>  
* RNF030. Suporte ao usuário pelo botão ajuda.

## Interfaces com Sistemas Externos
<sub> _Defina aqui se existem sistemas externos no qual o sistema em desenvolvimento deve se comunicar. Inclua as restrições entre estes sistemas como o formato em que os dados serão transportados de um para outro, a definição do protocolo de comunicação, etc. Defina aqui a interface que cada sistema irá fornecer (formato de dados)._ </sub>  
* RNF031. Não contém.

## Interfaces de Hardware
<sub> _Defina aqui se existe alguma interface de hardware necessária para o sistema, incluindo a estrutura lógica local, endereços físicos, comportamento esperado, etc._ </sub>  
* RNF032. Não contém.

## Interfaces de Comunicação
<sub> _Descreva aqui qualquer interface de comunicação com outros sistemas como LAN (Local Area Network), dispositivos de serviços remotos, etc._ </sub>  
* RNF033. Não contém.

## Licenciamento
<sub> _Defina aqui as condições de licenciamento e distribuição do sistema ou outras restrições que o software deva exibir._ </sub>  
* RNF034. O sistema de gerenciamento de torneios amadores será OpenSource.

## Legal
<sub> _Defina aqui todas as restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir._ </sub>  
* RNF035. O sistema de gerenciamento de torneios amadores utilizará o template disponível em <https://templated.co/spatial>. © TEMPLATED. All rights reserved.

## Padrões
<sub> _Defina aqui os padrões e referências  aplicáveis ao sistema em desenvolvimento. Por exemplo, defina aqui as restrições legais (legislação trabalhista, por exemplo), regulatórias, padrões da indústria para usabilidade, interoperabilidade, internacionalização, operacionalização, instruções normativas, etc._ </sub>  
* RNF036. Não contém.

## Documentação do sistema
<sub> _Defina aqui os requisitos para a documentação online do sistema, sistemas de ajuda e sobre o sistema, novidades, etc. Defina o que é esperado de documentação e quem será responsável por cria-la._ </sub>  
* RNF037. O site deve conter um sistema simplificado de ajuda para orientar o usuário sobre como utilizar as funcionalidades.
