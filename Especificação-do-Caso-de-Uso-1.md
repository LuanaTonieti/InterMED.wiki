## Feito por Luana Watanabe Tonieti

***

**Caso de Uso 1:**
Caso de Uso:  | Agendar uma Consulta
--------- | ------
Ator: | Paciente
Sumário: | O cliente solicita uma consulta médica, estipulando todos os parâmetros para a sua realização.
Pré-condições: | 1) O cliente deve estar cadastrado no sistema. 
||2) O cliente deve informar o tipo de consulta, a localização e uma data limite.
Pós-condições: | O sistema busca opções de consulta com base nos requisitos do cliente.

***

**Fluxo Principal:**
Cliente  | Sistema
--------- | ------
|1) O cliente escolhe a opção de agendar consulta. | 2) O sistema solicita a data limite, localização e a especialidade do médico.
|3) O cliente informa a data limite, localização e a especialidade do médico. | 4) O sistema verifica os dados e permite a solicitação da consulta.
|5) O cliente solicita a consulta. | 6) O sistema armazena os dados e inicia a busca por opções de consulta.


***

**Fluxo Alternativo:**
Cliente  | Sistema
--------- | ------
|1) O cliente escolhe a opção de agendar consulta. | 2) O sistema solicita a data limite, localização e a especialidade do médico.
|3) O cliente informa a data limite, localização e a especialidade do médico. | 4) O sistema verifica os dados 
||4.1) O sistema verifica incongruências nos dados (como por exemplo não existir hospital na localização informada) e retorna uma mensagem de erro para o cliente.
||4.2) Retorna ao passo 2 do fluxo principal.


***

**Fluxo de Exceção:**
Cliente  | Sistema
--------- | ------
|5.1) O cliente não solicita a consulta. | 5.1) O sistema aguarda 10 minutos, cancela a operação e retorna ao passo 2.