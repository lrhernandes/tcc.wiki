## CdU005 - Moderar Anúncios
<p>

**Resumo:** Gerenciar anúncios<br/>
**Tipo:** Concreto <br/>
**Atores:** Admin

## Fluxo Principal de Eventos:
### P1. Moderar anúncios
P1. 1. O sistema exibe a tela de gerenciamento de anúncios
[[IV012]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv0012).<br/>
P1. 2. O admin preenche os campos de busca por anúncio. <br/>
P1. 3. O sistema retorna lista de anúncios. <br/>
P1. 4. O admin solicita deletar anúncio pelo ícone de lixeira disponível em cada anúncio. <br/>
P1. 5. O sistema exibe mensagem de confirmação
[[MSG007]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg007)
[[RGN011]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn011).<br/>
P1. 6. O admin confirma a solicitação[[FE01]](#e1-o-admin-nega-as-alterações).<br/>
P1. 7. O sistema exibe mensagem de informação
[[MSG008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg008)
[[RGN013]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn013) <br/>.
P1. 8. O caso de uso se encerra com a atualização da lista de anúncios. 

## Fluxos de Exceção: 
### E1. O admin nega as alterações
E1. 1. O sistema descarta as alterações propostas. <br/>
E1. 2. O sistema informa mensagem de descarte das alterações
[[MSG009]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg009) 
[[RGN012]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn012).<br/>
E1. 3. O caso de uso se encerra com a exibição da tela de gerenciamento de anúncios
[[IV012]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv0012).


