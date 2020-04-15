## CdU004 - Determinar adoção
<p>

**Resumo:** Determinar a adoção de um anúncio <br/>
**Tipo:** Concreto <br/>
**Atores:** Client

## Fluxo Principal de Eventos:
### P1. Determinar adoção
P1. 1. O sistema exibe a tela de edição de anúncios 
[[IV006]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv006).
<br/>
P1. 2. O client solicita determinar a adoção do anúncio 
[[RGN008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#rgn008).
<br/>
P1. 3. O sistema retorna campo para pesquisa de adotante por nome de usuário.
<br/>
P1. 4. O client seleciona adotante e solicita salvar alterações
[[FE01]](#fluxos-de-exceção).
<br/>
P1. 5. O sistema exibe mensagem de confirmação
[[MSG007]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg007). 
<br/>
P1. 6. O client confirma adoção 
[[FE01]](#fluxos-de-exceção).
<br/>
P1. 7. O sistema desabilita o anúncio registra as alterações no banco de dados 
[[MSG008]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg008). 
<br/>
P1. 8. O caso de uso se encerra com a exibição da tela de anúncios do client 
[[IV008]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv008).

## Fluxos de Exceção:  
### E1. O client solicita cancelar alterações
E1. 1. O sistema descarta as alterações propostas no formulário de edição de clients.
<br/>
E1. 2. O sistema informa mensagem de descarte das alterações
[[MSG009]](https://github.com/lrhernandes/tcc/wiki/regras_mensagens#msg009).
<br/>
E1. 3. O caso de uso se encerra com a exibição da tela de edição dos dados de um anúncio
[[IV006]](https://github.com/lrhernandes/tcc/wiki/prototipos#iv006).
