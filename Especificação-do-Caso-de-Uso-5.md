## Feito por Juan Gabriel C. F. Pinheiro

***

**Caso de Uso 6:**
Caso de Uso:  | Confirmar disponibilidade
--------- | ------
Ator: | Atendente de Hospital e Atendente de Laboratório
Sumário: | O cliente recebe uma solicitação de uma consulta médica/exame com uma data limite e confirma ou não a sua realização, com base na disponibilidade da sua clínica.
Pré-condições: | O cliente deve estar cadastrado no sistema.
Pós-condições: | O sistema recebe as opções de consulta/exame disponíveis.

***

**Fluxo Principal:**
Cliente  | Sistema
--------- | ------
|1) O cliente escolhe a opção de solicitação de consulta/exame e verifica uma das solicitações | 2) O sistema solicita a aceitação ou a negação da consulta/exame.
|3) O cliente verifica a disponibilidade de sua clínica (agenda própria que o sistema não tem acesso) e escolhe aceitar a consulta/exame. | 4) O sistema solicita os dias e os horários disponíveis.
|5) O cliente informa os dias e os horários disponíveis. | 6) O sistema recebe os dados e permite a confirmação da disponibilidade.
|7) O cliente confirma a  disponibilidade. | 8) O sistema armazena os dados.

***

**Fluxo Alternativo:**
Cliente  | Sistema
--------- | ------
|1) O cliente escolhe a opção de solicitação de consulta/exame e verifica uma das solicitações. | 2) O sistema solicita a aceitação ou a negação da consulta/exame.
|3.1) O cliente verifica a disponibilidade de sua clínica (agenda própria que o sistema não tem acesso) e escolhe negar a consulta/exame devido a ausência de disponibilidade para realizá-la. | 4.1) O sistema armazena a negação da consulta/exame.

***

**Fluxo de Exceção:**
Cliente  | Sistema
--------- | ------
|1.1) O cliente não verifica a solicitação em até 2 dias antes da data limite. | 2.1) O sistema armazena a negação da consulta/exame.