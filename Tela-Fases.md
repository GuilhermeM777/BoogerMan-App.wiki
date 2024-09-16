<div align="center">

> ![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/b217385d-5922-4982-89fa-eb96d3843215)

</div>


***

Já na tela de fases, o maior diferencial notável, além dos elementos encontrados aqui e nas demais telas, é desses botões no meio da tela, que são como se fosse uma lista que quando você clicar, levará a outra tela para mostrar a fase específica selecionada, usando o: ListView

# ListView

A widget ListView no Flutter é um componente fundamental para exibir uma lista de itens roláveis em um aplicativo. Ele é usado quando você precisa mostrar uma grande quantidade de itens em uma única tela e deseja que o usuário possa rolar para ver todos os itens. A ListView é altamente personalizável e oferece várias opções de layout e comportamento.

scrollDirection: Define a direção em que a lista pode ser rolada. Pode ser horizontal (Axis.horizontal) ou vertical (Axis.vertical).

children: Uma das maneiras mais simples de criar uma ListView é passando uma lista de widgets como seus filhos. Cada widget na lista representa um item na ListView.

itemBuilder: Uma abordagem mais eficiente, especialmente para listas grandes, é usar o itemBuilder. Ele cria os itens da lista sob demanda conforme a rolagem é feita, o que ajuda a manter o desempenho. O itemBuilder recebe um callback que constrói cada item da lista com base em seu índice.

separated: Uma variação de ListView é o ListView.separated, que é semelhante ao ListView.builder, mas permite que você adicione um widget separador entre os itens. Isso é útil quando você precisa de uma linha divisória ou espaço entre os itens da lista.

physics: Define o comportamento de rolagem da lista. Por padrão, é definido como AlwaysScrollableScrollPhysics(), o que significa que a lista pode ser rolada indefinidamente. No entanto, você pode personalizar o comportamento de rolagem conforme necessário.
controller: Permite controlar a rolagem da lista manualmente. Você pode usar um ScrollController para rolar para uma posição específica da lista, animar a rolagem e muito mais.

padding: Define o preenchimento em torno da lista.

shrinkWrap: Se definido como true, a ListView tentará ser tão grande quanto o espaço disponível. Isso é útil quando a ListView está dentro de outro widget que tem uma altura definida.

reverse: Quando definido como true, a ListView será rolada no sentido contrário, ou seja, o primeiro item estará na parte inferior e o último item na parte superior.

 ***
# Elementos Aplicados

![image](https://github.com/user-attachments/assets/57980b6a-a300-4dfe-8cdd-dc216dd95288)

Aqui está a tela completa, com todos os elementos já colocados nele.

![image](https://github.com/user-attachments/assets/d16a1a2f-4cbc-4e5a-bd51-6a26409e6fec)

Tirando o básico nessa parte, temos também o método createState() retorna um objeto da classe TelaDeFasesState, que gerencia o estado do widget.

![image](https://github.com/user-attachments/assets/905c581f-251d-441f-b7e4-bdf27213d934)

final AudioPlayer _audioPlayer = AudioPlayer();: Um objeto da classe AudioPlayer é criado para controlar a reprodução de áudio (músicas das fases).

![image](https://github.com/user-attachments/assets/ac636bc3-a51a-48ad-b0f2-e1d5c7d89969)

Tendo o método dispose() é chamado quando o widget é removido da árvore de widgets. Aqui, o AudioPlayer é liberado para evitar consumo de recursos desnecessários

![image](https://github.com/user-attachments/assets/eef072ff-42f5-4165-8113-5b7d59d9ec45)

Método _playMusic(String musica):

- Este método é chamado para tocar a música de uma fase específica.
- Primeiro, para a música que estiver tocando (await _audioPlayer.stop()).
- Depois, carrega o arquivo de música associado à fase (_audioPlayer.setSource(AssetSource(musica))).
- Finalmente, começa a reproduzir a música (await _audioPlayer.resume()).

![image](https://github.com/user-attachments/assets/9466e2aa-6cb4-479e-813d-b4280622644a)

![image](https://github.com/user-attachments/assets/d5a7d7df-44a1-41eb-8adb-9e83aef7d5f6)

## Explicação do layout
- AppBar: Define o cabeçalho da página com o título "Fases" e uma cor de fundo verde.
- ListView.builder: Constrói uma lista de itens com base na quantidade de fases (lista fases).
> Para cada item na lista, é criado um Card com um ListTile:
- leading: Exibe a imagem da fase.
- title: Exibe o nome da fase.
- subtitle: Exibe a descrição da fase.
- onTap: Quando o item é clicado, a música da fase é tocada e uma mensagem (snackbar) é mostrada.

## Funcionamento Geral
O usuário vê uma lista de fases, com uma imagem, nome e descrição.
Ao tocar em uma fase, a música associada a essa fase começa a tocar, e uma notificação ("Tocando: Nome da Fase") é exibida na parte inferior da tela.