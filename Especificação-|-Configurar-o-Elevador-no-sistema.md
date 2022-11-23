
|                   |                                                Configurar o Elevador no sistema                                                        |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | User Master                                                                                          |                                                                                  
| Pré-Condições     | Os elevadores estão previamente instalados no edifício e seus respectivos dados são conhecidos. O Usuário Master está identificado no sistema.          |
| Pós-Condições     | Os dados do conjunto de elevadores do edifício são incluídos no sistema Elevador Inteligente. |
                                                                                                               

***

### Fluxo Principal:
    1. O Usuário Master insere a quantidade de andares do edifício.  
    2. O Usuário Master insere a quantidade de elevadores por andar.  
    3. O Usuário Master informa os andares atendidos por cada elevador.  
    4. O sistema realiza a operação de inclusão desejada. 

### Fluxo Alternativo:
    1, 2 ou 3. O mantenedor entra com um valor inválido.  
         • O sistema exibe uma mensagem de erro e solicita que tente novamente 

***