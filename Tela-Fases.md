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

 