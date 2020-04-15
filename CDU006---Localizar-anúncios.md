## CdU006 - Localizar Anúncios
<p>

**Resumo:** Localizar anúncios com base na localização e filtros<br/>
**Tipo:** Concreto <br/>
**Atores:** Client

## Fluxo Principal de Eventos:
### P1. Localizar anúncios
P1. 1. O sistema exibe a tela principal do client
[[IV004]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv004).<br/>
P1. 2. O usuário preenche os campos que tem interesse em filtrar no formulário de pesquisa
[[RGN010]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens/#rgn010).<br/>
P1. 3. O usuário solicita enviar os dados do formulário para fazer pesquisa de anúncios no sistema
[[FE01]](#e1-client-cancela-envio/).<br/>
P1. 5. Retorna a listagem de anúncios com base nos filtros estipulados. <br/>
P1. 6. {Sistema retorna lista} O caso de uso se encerra com anúncios em lista e no mapa (Especifica em 
[[CDU007 - Localizar anúncios - Localizar no mapa]](https://github.com/lrhernandes/tcc/wiki/CDU007---Localizar-an%C3%BAncios---Localizar-no-mapa)).

## Fluxos de Exceção:  
### E1. Client cancela envio
E1. 1. O client não envia o formulário de pesquisa
E2. 2. O fluxo alternativo se encerra descartando os dados do formulário e retornando ao fluxo principal em P1.1.
