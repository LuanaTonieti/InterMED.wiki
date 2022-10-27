## Diagrama de Casos de Uso: 
<img src= https://github.com/LuanaTonieti/InterMED/blob/main/Diagrama_de_Casos_de_Uso/Diagrama_de_Casos_de_Uso.jpg/>

## Dicionário de dados: 

***

|**Atores** |
|--------- |
|1) Paciente: Usuário que utilizará o sistema para agendar consultas médicas e exames laboratoriais.  |
|2) Atendente de Hospital: Usuário que utilizará o sistema para confirmar a disponibilidade de consultas e agendá-las. |
|3) Atendente de Laboratório: Usuário que utilizará o sistema para confirmar a disponibilidade de exames e agendá-los, além de enviar os resultados desses exames para a InterMED. | 

***

**Caso de Uso 1:**
Caso de Uso:  | Agendar uma Consulta
--------- | ------
Ator: | Paciente
Descrição: | O usuário solicita uma consulta médica, estipulando o tipo de consulta, a localização, o convênio e uma data limite.


***

**Caso de Uso 2:**
Caso de Uso:  | Acompanhar solicitações
--------- | ------
Ator: | Paciente
Descrição: | O usuário acessa o software e verifica as opções de consulta/exame, baseado em suas solicitações, podendo escolher a opção mais adequada para ele.

***

**Caso de Uso 3:**
Caso de Uso:  | Agendar exame se necessário
--------- | ------
Ator: | Paciente
Descrição: | Caso o usuário tenha que fazer algum exame, ele faz a solicitação, estipulando a localização, o convênio e uma data limite.


***

**Caso de Uso 4:**
Caso de Uso:  | Pagamento(s)
--------- | ------
Ator: | Paciente
Descrição: | O usuário realiza o pagamento de suas consultas e exames.

***

**Caso de Uso 5:**
Caso de Uso:  | Confirmar disponibilidade
--------- | ------
Ator: | Atendente de Hospital e Atendente de Laboratório
Descrição: | O usuário recebe uma solicitação de uma consulta médica/exame e retorna no software as opções disponíveis, com base na disponibilidade da sua clínica.

***

**Caso de Uso 6:**
Caso de Uso:  | Agendar consulta
--------- | ------
Ator: | Atendente de Hospital 
Descrição: | O usuário verifica novamente a disponibilidade para realizar a consulta. Caso a mesma ainda esteja disponível, a consulta é marcada em definitivo.

***

**Caso de Uso 7:**
Caso de Uso:  | Confirmar presença do paciente
--------- | ------
Ator: | Atendente de Hospital e Atendente de Laboratório
Descrição: | O usuário confirma a presença do paciente para a realização da consulta/exame, além de também confirmar a presença no software.

***

**Caso de Uso 8:**
Caso de Uso:  | Agendar exame
--------- | ------
Ator: | Atendente de Laboratório
Descrição: | O usuário verifica novamente a disponibilidade para realizar os exames. Caso a mesma ainda esteja disponível, os exames são marcados em definitivo.

***

**Caso de Uso 9:**
Caso de Uso:  | Enviar os resultados
--------- | ------
Ator: | Atendente de Laboratório
Descrição: | O usuário envia para o software os resultados dos exames realizados.