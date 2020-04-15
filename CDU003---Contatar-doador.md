## CdU003 - Contatar doador
<p>

**Resumo:** Adotante contata doador para sinalizar interesse em adoção<br/>
**Tipo:** Concreto <br/>
**Atores:** Client

## Fluxo Principal de Eventos:
### P1. Enviar mensagem para doador
P1. 1. Sistema exibe tela de descrição de anúncio [[IV007]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv007).<br/>
P1. 2. O client solicita enviar mensagem por WhatsApp [[FA01]](#a1-enviar-mensagem-por-whatsapp) ou E-mail [[FA02]](#a1-enviar-mensagem-por-e-mail).<br/>
P1. 3. O caso de uso se encerra na mesma tela de descrição do anúncio com o redirecionamento para contato externo em novas abas do nagevador.<br/>

## Fluxos Alternativos:  
### A1. Enviar mensagem por WhatsApp
A1. 1. O sistema retorna nova guia do navegador com conversa no WhatsApp entre doador e adotante [[RGN007]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens/#rg007).<br/>
A1. 2. O fluxo alternativo retorna ao fluxo principal em P1. 3.<br/>
  
### A2. Enviar mensagem por e-mail
A2. 1. O sistema retorna nova guia do navegador com conversa por e-mail entre doador e adotante [[RGN007]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens/#rg007).<br/>
A2. 2. O fluxo alternativo retorna ao fluxo principal em P1. 3.<br/>

