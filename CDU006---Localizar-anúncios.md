## CdU006 - Localizar Anúncios
<p>

**Resumo:** Localizar anúncios com base na localização e filtros<br/>
**Tipo:** Concreto <br/>
**Atores:** Client ou Anon

## Fluxo Principal de Eventos:
### P1. Localizar anúncios
P1. 1. O sistema exibe o formulário de pesquisa por anúncios na tela principal do client
[[IV004]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv004) ou na tela inicial para usuários não autenticados [[IV001]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv001).<br/>
P1. 2. O usuário preenche os campos que tem interesse em filtrar no formulário de pesquisa
[[RGN010]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens/#rgn010).<br/>
P1. 3. O usuário solicita enviar os dados do formulário para fazer pesquisa de anúncios no sistema
[[FE01]](#e1-usuário-cancela-envio).<br/>
P1. 5. {Sistema retorna lista} O caso de uso se encerra com a listagem de anúncios com base nos filtros estipulados (Especifica em 
[[CDU007 - Localizar anúncios - Localizar no mapa]](https://github.com/lrhernandes/tcc/wiki/CDU007---Localizar-an%C3%BAncios---Localizar-no-mapa) para usuários autenticados como client).

## Fluxos de Exceção:  
### E1. Usuário cancela envio
E1. 1. O usuário não envia o formulário de pesquisa. <br/>
E2. 2. O fluxo alternativo se encerra descartando os dados do formulário e retornando ao fluxo principal em P1.1.
