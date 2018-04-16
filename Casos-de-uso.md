### Histórico da Revisão
| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 11/04/2018| 0.1 |Finalização do documento com preenchimento dos tópicos planejados | Eduardo Vital e Geovanni Oliveira |  
| 16/04/2018| 0.2 |Passado do documento de caso de uso  do Google Drive para a Wiki | Eduardo Vital e Geovanni Oliveira |  
-------------------------------------------------------------------------------------------------
Número: UC01  
Nome: O usuário está presente na FGA  
Ator(es): usuário   
Descrição: O usuário está presente na FGA e abre o aplicativo no mesmo prédio em que o local de destino se encontra.  
Precondição: GPS ativado  
Fluxo básico:  
1. O usuário abre o aplicativo
2. O usuário pesquisa um local no aplicativo
3. O sistema responde com o local de destino
4. O local está situado no mesmo prédio em que o usuário se encontra
5. O aplicativo exibe em destaque a localização da sala de destino.
6. O usuário anda pela rota e chega ao destino final
7. Ao entrar dentro da sala de destino aparece a mensagem: “Você chegou ao seu destino final”
Fluxo Alternativo:
Fluxo alternativo 1
1. O usuário abre o aplicativo
2. O usuário pesquisa um local no aplicativo
3. O sistema responde com o local de destino
4. É verificado que o local se encontra fora do prédio em que o usuário se encontra
5. ir para UC02

Fluxo alternativo 2
1. O usuário abre o aplicativo
2. O usuário pesquisa um local
3. O GPS está desativado
4. ir para UC03

Número: UC02  
Nome: Usuário está fora do prédio da FGA  
Ator: Usuário  
Descrição: O usuário está com o GPS ligado e as coordenadas geográficas indicam que ele está distante do prédio da FGA.  
Precondição: GPS ativado  
Fluxo básico:  
1. O usuário abre o aplicativo
3. O usuário pesquisa um local no aplicativo
3. O sistema responde com o local de destino
4. É carregado na tela do aplicativo a posição atual do usuário e o caminho até que chegue no prédio da FGA
5. Ao chegar próximo ao prédio da FGA, o aplicativo exibe o mapa detalhado das salas da FGA e mostra a localização atual do usuário
6. Quando o usuário se posiciona próximo a entrada do prédio de destino é exibido em destaque a localização da sala de destino
7. Ao entrar dentro da sala de destino aparece a mensagem: “Você chegou ao seu destino final”
Fluxo Alternativo:
1. O usuário abre o aplicativo
2. O usuário pesquisa um local no aplicativo
3. O sistema responde com o local de destino
4. O local está situado no mesmo prédio em que o usuário se encontra
5. Ir para UC01

Número: UC03  
Nome: Não é possível obter a localização do usuário  
Ator: Usuário  
Descrição: O usuário está com o GPS desligado, não sendo possível saber sua localização atual.  
Precondição: O GPS está indisponível.  
Fluxo básico:   
1. O usuário abre o aplicativo
2. O usuário pesquisa um local no aplicativo
3. O sistema responde com o local de destino
4. É carregado na tela do aplicativo o mapa geral da FGA, com o prédio onde está localizado o local de destino destacado


Fluxo Alternativo:   
  
Fluxos:   
Usuário está em um   
