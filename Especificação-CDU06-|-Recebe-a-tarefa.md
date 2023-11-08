|  | CDU06 - Recebe a tarefa |
| --- | --- |
| Atores | Consultor N1, Consultor N2 |
| Função | Notificar consultor N2 sobre nova tarefa. |
| Pré-Condições | Cliente ter realizado pagamento de forma correta. |
| Pós-Condições | Cliente envia feedback para Consultor N2 necessitando correção ou não. |
***
## <strong>Fluxo Principal</strong>
1.	Consultor N1 envia o chamado para o Consultor N2.
2.	O sistema envia uma notificação para o Consultor N2 informando que o Consultor N1 enviou um chamado para ele.

***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo.
***
## <strong>Fluxo de Exceção</strong>
1.	A partir do passo 1, o sistema não envia o chamado para o Consultor N2, apresentando um erro para o Consultor N1.
2.	A partir do passo 2, o sistema não notifica o Consultor N2 do chamado novo em sua fila.

