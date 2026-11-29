# Firmware 1.10

A versão 1.10 unifica o firmware das instalações por Git e das novas imagens.
Antes de aplicar uma atualização, o PagaLava verifica se o serviço consegue
carregar o código novo. Se a verificação após a aplicação falhar, repõe os
ficheiros anteriores. Os diagnósticos ajudam a identificar a versão em
execução e se ficou um reinício pendente.

## Botão «Upgrade» no gerir

Nos ensaios com as versões que estão em serviço, o botão teve estes efeitos:

| Versão de partida | Resultado observado |
| --- | --- |
| 1.7, 1.7.1 e 1.8 sem script de reversão | Atualiza e reinicia o serviço automaticamente quando tem permissão para o reiniciar sem palavra-passe. |
| 1.3 | Atualiza os ficheiros. O processo continua a executar a versão 1.3 até desligar e voltar a ligar o equipamento ou reiniciar o serviço por outra via. Os comandos de reinício do serviço e do equipamento da própria versão 1.3 falharam no ensaio. |
| 1.8 com script de reversão | Fica na versão 1.8. Requer desbloqueio manual. |
| Imagem 1.9 | Recusa a atualização pelo botão. É preciso gravar o cartão com uma imagem validada. |
