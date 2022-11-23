
|                   |                                                Emitir Cartão                                                       |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | User Master                                                                                          |                                                                                  
| Pré-Condições     | Ter usuário necessitando de cartão para poder chamar elevador para o andar que ele deseja .          |
| Pós-Condições     | User terá acesso para poder chamar o elevador para o seu andar. |
                                                                                                               

***

### Fluxo Principal:
    1.User Master cadastra usuário no sistema 
        1a. Define a data de expiração conforme o tempo que o usuário irá permanecer no hotel 
        1b. User Master cadastra facial do usuário para o acesso VIP 
    2.User Master emite o cartão para acesso do mesmo para o uso dos elevadores 

### Fluxo Alternativo:
    1.User Master fica sem cadastrar o usuário no sistema 
        1a. Tempo de expiração definido errado 
        1b. User Master não cadastra facial para acesso VIP 
    2.User Master não emite cartão para que o usuário tenha acesso aos elevadores 

***