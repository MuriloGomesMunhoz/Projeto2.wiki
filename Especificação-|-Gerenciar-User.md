
|                   |                                                Gerenciar User                                                        |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | User Master                                                                                          |                                                                                  
| Pré-Condições     | O User Master está autenticado no sistema.          |
| Pós-Condições     | Os dados do User são inseridos, alterados ou removidos do sistema. |
                                                                                                               

***

### Fluxo Principal:
    1.O User Master seleciona a opção de incluir User. 
    2. O User Master entra com o nome, andar preferencial e telefone de contato do User e confirma os dados fornecidos.  
    3. O sistema realiza a operação desejada. 

### Fluxo Alternativo:
    1a. O User Master seleciona a opção de alterar atributos do User.  
        1. O User Master modifica os atributos desejados.  
        2. O sistema armazena as informações em banco de dados.  
 
    1b. O Usuário Master seleciona a opção de remover User.  
        1. O User Master seleciona o User a remover do sistema.  
        2. O User Master confirma a operação de remoção.  
        3. O sistema exclui o User da base de dados 

***