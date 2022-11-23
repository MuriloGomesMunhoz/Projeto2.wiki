
|                   |                                                Chamar o Elevador                                                        |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | User                                                                                           |                                                                                  
| Pré-Condições     | O User possui um cartão de acesso ao sistema. O edifício possuir sistema de Elevador Inteligente e os elevadores funcionando perfeitamente.          |
| Pós-Condições     | O User é atendido com o elevador que o leva ao andar desejado da maneira mais otimizada possível. |
                                                                                                               

***

### Fluxo Principal:
    1.O User insere o cartão no painel de acesso do Elevador Inteligente.  
    2.O sistema verifica a validade do cartão e identifica o User.   
    3.O sistema exibe o andar preferencial do User.  
    4.O User confirma o andar sugerido.  
    5.O sistema informa o elevador a ser tomado.  
    6.O User se dirige ao elevador informado.  

***

### Fluxo Alternativo:
    2.O cartão utilizado está em situação irregular.  
        •O sistema informa que a validade expirou.  
        •O User se dirige ao Usuário Master para regularizar a situação.  
    3.O User deseja ir a outro andar que não o preferencial.  
        •O User informa o andar desejado no painel do Elevador Inteligente.  
    5.Todos os elevadores estão lotados.   
        •O sistema pede ao User que aguarde alguns segundos.  
    6.O elevador informado encontra-se lotado.  
        •O User retorna ao painel de acesso e repete a operação 

***