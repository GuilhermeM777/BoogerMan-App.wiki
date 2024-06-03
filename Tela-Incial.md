<div align="center">

>  ![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/ef0e533d-6894-4751-9c3d-65bbcd9d9697)

</div>

***

Aqui temos a Tela Inicial do nosso aplicativo, sendo a primeira coisa que o usuário verá a abrir o aplicativo, nele podemos já fez a AppBar de primeira, com o um símbolo de três risquinhos e um de uma seta voltando, o de três riscos é um menu para mostrar as outras telas que o usuário pode interagir e ir para elas, e a seta é como sua descrição, ela voltará para tela anterior que o usuário passou.
A sua imagem foi colocada no centro, pra dar um destaque à ela, sendo a capa do jogo, e abaixo de tudo isso tem um container com um text dentro dele, para a descrição inicial sobre o jogo.

***
<div align="center">

>  ![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/e7a7b2c6-b53a-410d-a81e-fe147c38f268)

</div>

***

## Versão Codificada

![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/9fcf345d-fb8b-4df1-b456-ddeec6229ba5)

Ainda não está na fase final, porém, optei por fazer com que essa tela inicial tivesse os caminhos de mais fácil acesso no seu centro, já que fica mais prático e intuitivo para os usuário, colocando a introdução mais abaixo para não ficar tanta coisa na sua parte central, para fazer os botões foi relativamente simples.

![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/02e3eb61-b962-4b46-b95a-3162f3e92e1f)

Aqui eu coloquei primeiramente um espaçamento que haveria nos botões com o **const SizedBox(height: 20)**, e para a programação dos botões foi junto com a navegação que foi usado esse código.

![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/9a943842-2b24-4caa-b468-6906f32c8755)

Já aqui, comecei o código indicando o **ElevatedButton** assim fazendo com que tenha o botão, no qual foi encaminhado um **Navigator**, que justamente vai ligar minhas telas, e o caminho delas sendo o **MaterialPageRoute** que vai ter um *Builder* associado colocando a tela para qual o botão quer que vá, e fiz isso em todos os botões ligando com as telas: História, Personagens e Fases.

![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/398fcab6-8043-450e-a492-7bbc3f81fe6f)

Já para o texto que tem abaixo dos botões, só foi utilizado o *Container*, elemento que já estava presente no protótipo para armazenar e organizar o texto que ficaria dentro, no qual conta brevemente sobre o jogo para o usuário se situar do que está acontecendo, que foi definido com **child: const Text(** que vai criar o texto que seria contido dentro do *Container*

![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/be71d16c-2ef2-4452-9481-143713e70e43)

Adicionei a capa do jogo logo abaixo da introdução, invertendo a ordem que estava no esboço principal da tela. Sendo utilizado o **Image.network(** que foi o que melhor ficou no aplicativo, após colocar o link dele, só ajustei seu *Width* e *Height* e logo após novamente um **const Text(** para adição do texto falando que a imagem é a capa do jogo.