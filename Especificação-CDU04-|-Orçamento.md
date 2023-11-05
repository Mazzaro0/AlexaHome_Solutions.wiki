|  | CDU04 - Orçamento |
| --- | --- |
| Atores | Cliente e Consultor N1|
| Função | Realizar o envio do orçamento após análise da ação que será necessária no chamado |
| Pré-Condições | Agendamento esteja concluído no chamado  |
| Pós-Condições | Cliente aceita ou não o orçamento |
***
## <strong>Fluxo Principal</strong>
1. Consultor N1 envia o orçamento para o cliente;
2. Cliente recebe uma notificação informando que ele tem uma pendência a ser verificada.
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo.
***
## <strong>Fluxo de Exceção</strong>
1. A partir do passo 1, o sistema não envia o orçamento para o cliente, apresentando erro de envio para o Consultor N1;
2. A partir do passo 2, o sistema não notifica o cliente que há uma pendência a ser verificada.
