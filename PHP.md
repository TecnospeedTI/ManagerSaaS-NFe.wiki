#Como testar o Manager SaaS utilizando `PHP`

Este tutorial leva em consideração que você tenha um conhecimento básico da linguagem PHP e tenha um servidor como o `XAMP` ou `WAMP`, rodando em sua maquina.
* Caso você não tenha um servidor, você pode realizar o download [aqui!](http://tsdn.tecnospeed.com.br/blog-da-tecnospeed/post/como-emitir-nf-e-com-php)

Agora que você já possui o servidor, podemos iniciar os testes!
***
## Mão na massa!
Este tutorial tem como objetivo mostrar como é feita a comunicação com o `Manager SaaS` através das requisições HTTP, nele vamos verificar exemplos para `Enviar`, `Consultar`, `Imprimir` e `Cancelar` a nota.

### `Envio`
> Parâmetros necessários
 - Grupo
  - Se refere ao nome do grupo no qual a empresa que está emitindo a nota faz parte.
 - CNPJ
  - Ele é de acordo com a empresa que está emitindo a nota.
 - Arquivo
  - Ele é referente aos dados da nota que vamos emitir.

