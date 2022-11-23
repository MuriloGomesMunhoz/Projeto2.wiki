
|                   |                                                Consultar Viagens Elevadores                                                      |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Administrador                                                                                         |                                                                                  
| Pré-Condições     | Ter elevador instalado, configurado e sendo utilizado.           |
| Pós-Condições     | Obter informações necessárias sobre elevadores e usuários ou qualquer dado desejado. |
                                                                                                               

***

### Fluxo Principal:
    1.O Administrador insere as informações de data e hora da viagem. 
    2.O Administrador insere as informações referente ao elevador que deseja buscar. 
    3.O Sistema verifica a integridade das informações. 
    4.O Sistema Exibe para o administrador as informações disponíveis no sistema. 

### Fluxo Alternativo:
    1, 2 e 3. Algum problema com os dados, onde impede de ter os dados. 
       4.Informação não estava cadastrada retornando uma exceção no sistema. 

***