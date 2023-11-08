|  | CDU03 - Chamado |
| --- | --- |
| Atores | Cliente |
| Função | Cliente abre um chamado para que o Consultor N1 analise.|
| Pré-Condições | Cliente estar logado no aplicativo. |
| Pós-Condições | Envia o chamado para o Consultor N1 analisar. |
***
## <strong>Fluxo Principal</strong>
1.	O cliente clica em abrir chamado.
2.	O sistema apresenta um formulário para o Cliente.
3.	O Cliente preenche o formulário com informações necessárias para a análise do Consultor N1.
4.	O sistema válida as informações escritas no formulário.
5.	O sistema envia o chamado para o consultor N1.

***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo.
***
## <strong>Fluxo de Exceção</strong>
1.	A partir do passo 4, o sistema pode identificar informações inválidas no formulário preenchido, solicitando a alteração do Cliente.
2.	A partir do passo 5, o sistema pode não enviar o chamado para o Consultor N1 e apresenta uma tela de erro ao Cliente
