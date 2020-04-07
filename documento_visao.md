# Documento de Visão  

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||
  
## 1. Objetivo  
Desenvolver uma aplicação web para intermediar a doação e adoção de animais de estimação. Garante a adoção dos animais através de um um termo de responsabilidade e busca sempre encontrar os animais mais próximos do adotante.

## 2. Descrição do Problema  
O problema de| Falta de aplicações completamente gratuitas que centralizam a doação e adoção de animais de estimação
-------------|-------------------------------------
afeta| Diversos aspectos sociais, como a saúde pública, afetada diretamente pelo crescimento populacional de animais errantes, bem como no bem-estar desses animais e aumento da incidência de abandono.
cujo impacto é| A disseminação de doenças entre estes, podendo, ainda, estender-se aos humanos, além da expectativa de vida baixíssima desses animais, quando comparada com animais domesticados. 
uma boa solução seria| O desenvolvimento de uma plataforma digital para intermediar a doação e  adoção de animais e que possua contato interno na ferramenta, opções de filtros baseados na localização do doador e do animal, assim como termos e formulários que garantam uma adoção segura.


## 3. Definição das Partes Interessadas 
### Time de Desenvolvimento
Nome|Descrição|Responsabilidades
-----|------|---------
Desenvolvedor |Desenvolver a aplicação, assim como todas sua documentação|Garantir a pesquisa, documentação, diagramação, prototipagem, desenvolvimento da plataforma e testes de sistema


## 4. Descrição do Produto 
Para| Usuários interessados na doação e adoção de animais de estimação  
----|------  
Que | Necessitam de uma plataforma centralizada que facilite a busca por um "pet"  
O   | GetPet
É um| Aplicativo web dinâmico
Que | Centraliza o processo de doação e adoção em uma única plataforma, utiliza de mecânicas de geolocalização para filtragem de anúncios, valida o adotante através da data de nascimento e termo de compromisso e permite a criação de anúncios de diversos tipos de animais, como roedores e pássaros. 
Ao contrário| do Bicho de Rua, Procure1Amigo, Amigo não se Compra, Facebook e MeAoDote
Nosso produto| Atende a todas as necessidades dos usuários. 


## 5. Necessidades e Funcionalidades do Produto  
### 1. Anúncios de doações
 - **Benefício**: Critico
 - **Funcionalidades**:  
    1. Cadastrar anúncios
       - Atores Envolvidos: client
    2. Editar anúncios 
       - Atores Envolvidos: client
    2. Deletar anúncios 
       - Atores Envolvidos: client

### 2. Pesquisar anúncios 
 - **Benefício**: Critico
 - **Funcionalidades**:  
    1. Pesquisar anúncios em lista
       - Atores Envolvidos: client ou sistema (na inicialização da tela principal)
    2. Pesquisar anúncios no mapa
       - Atores Envolvidos: client ou sistema (na inicialização da tela principal)

### 3. Gerenciar usuários
 - **Benefício**: Critico
 - **Funcionalidades**:  
    1. Cadastrar usuários
       - Atores Envolvidos: client
    2. Editar usuários
       - Atores Envolvidos: client
    3. Deletar usuários
       - Atores Envolvidos: client

### 4. Gerenciar login
 - **Benefício**: Critico
 - **Funcionalidades**:  
    1. Criar sessão
       - Atores Envolvidos: client e admin
    2. Deletar sessão
       - Atores Envolvidos: client e admin

### 5. Chat
 - **Benefício**: Importante
 - **Funcionalidades**:  
    1. Criar conversa a partir do botão "Adotar"
       - Atores Envolvidos: client
    2. Deletar conversas
       - Atores Envolvidos: usuários
    3. Listar conversas através do menu lateral
       - Atores Envolvidos: client
    4. Listar conversas através do botão "Adotar"
       - Atores Envolvidos: client

### 6. Gerenciar anúncios
 - **Benefício**: Importante
 - **Funcionalidades**:  
    1. Deletar anúncios problemáticos
       - Atores Envolvidos: admin

### 7. Gerenciar perfis
 - **Benefício**: Interessante
 - **Funcionalidades**:  
    1. Deletar usuários problemáticos
       - Atores Envolvidos: admin super

## 6. Proposta de Solução Tecnológica Escolhida  
A aplicação será desenvolvida com HTML,CSS e JavaScript. Como framework backend será aplicado o Node.js e para o frontend o React.js. O banco de dados SQL da aplicação será o MySQL e a API de Geolocalização do Google Maps será utilizada. Dependências para o desenvolvimento backend:<br/>
* axios: cliente HTTP para consimir APIs
* cors: conexão entre aplicações de diferentes domínios
* express: listagem e mapeamento de rotas
* nodemon: monitoramento de alterações e atualização do servidor
* sequelize: ORM para conexão com o banco de dados
* socket.io: Websocket para criação de chat em tempo real

## 7. Restrições  
_Relacionar os fatores que afetam a perfeita implementação das características propostas para o sistema, descrevendo premissas assumidas; restrições à modelagem, implantação e operacionalização do sistema; e dependências que estes fatores geram em relação ao desenvolvimento do aplicativo, explicitando os riscos e impactos envolvidos.   
Exemplos de Restrições:  
**Funcionais/Negócio** - Relacionar as restrições funcionais do sistema. (Ex.: “O sistema não deve permitir a visualização dos dados cadastrais do cliente, caso a declaração esteja cancelada, ou o usuário não pertença à unidade de arquivamento dos fornecedores.”)  
**Tecnológicas** - O aplicativo poderá ser executado nos navegadores Internet Explorer versão 4.0 e Mozilla Firefox;  
**Operacionais** - Relacionar as restrições operacionais do sistema; mapeamento de Perfil por Funcionalidade. (Ex.: “As bases de assunto e as tabelas de domínio devem estar devidamente criadas no ambiente XPTO para permitir a correta execução do sistema; a funcionalidade XPTO02 só é permitida para o perfil X.”)_
 



