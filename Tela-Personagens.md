<div align="center">

> ![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/0856fbfe-d610-4ef1-bd1e-2a88c3ae0a72)

</div>


***


A tela de personagens, contém os mesmo elementos da outra tela, o AppBar de nenhuma vem a mudar, a não ser pelo título delas, justamente para fazer com que o aplicativo fique dinâmico, com o diferencial existente nessa tela sendo o: Carousel Slides. Utilizando os mesmos conceitos de antes, os elementos são distribuídos na tela de forma com que se assemelhe aos demais, utilizando, além do App Bar, Container, Column, Text, Image. Armazendo a imagem e os textos em um Container, e o Column para configuração dos mesmos.

# Carousel Slides
Apresentação de Múltiplos Itens: A widget Carousel Slides pode exibir vários itens de uma vez no carrossel, tornando-a útil para mostrar lista de itens horizontais.

Personalização da Aparência: Você pode personalizar a aparência do carrossel de várias maneiras, incluindo a personalização do design dos itens, o espaçamento entre os itens e a aparência dos controles de navegação.

Suporte a Gestos: A widget suporta gestos padrão do Flutter, como deslizar para a esquerda ou direita para navegar entre os slides. Isso torna a experiência do usuário mais intuitiva e familiar.

Animações Suaves: O carrossel de slides geralmente apresenta animações suaves ao passar de um item para outro, criando uma transição agradável entre os slides.

Suporte a Conteúdo Personalizado: Além de simplesmente exibir imagens ou textos, a widget Carousel Slides também suporta conteúdo personalizado em cada slide. Isso significa que você pode exibir qualquer widget dentro de um slide, como botões, formulários, ou até mesmo outra instância do carrossel de slides.

Responsividade: O carrossel de slides pode ser responsivo, ajustando-se automaticamente ao tamanho da tela do dispositivo em que o aplicativo está sendo executado.

Controle de Navegação: Você pode fornecer controles de navegação personalizados, como botões de seta ou pontos indicativos, para permitir que os usuários naveguem pelos slides de maneira mais precisa.

***

<div align="center">

>  ![image](https://github.com/GuilhermeM777/BoogerMan-App/assets/127865701/77f7ea7d-1a56-4515-a48c-e608d09b6003)

</div>

***

# Elementos Aplicados

![image](https://github.com/user-attachments/assets/07591b46-f19b-46e2-83bf-8b2f9307f584)

Como dito anteriormente, iriamos ainda adicionar o Carrousel Slider a nossa tela de personagens, e agora podemos ver como funcionar, na foto acima, está o primeiro personagem que irá aparecer quando o usuário abrir a tela. 

![image](https://github.com/user-attachments/assets/e259c910-024b-4c08-93d4-33ca716bc494)

Aqui mostrando outro personagem, as imagens trocam após um tempo, mas o usuário pode deslizar para o lado para conseguir passar o personagem. 

![image](https://github.com/user-attachments/assets/41953fdd-9ca2-4a10-81b4-8a52c3740047)

O que eu fiz aqui foi fazer uma lista constante para personagem, contendo 3 campos
- image: Caminho da imagem do personagem.
- name: Nome do personagem.
- description: Descrição do personagem.

![image](https://github.com/user-attachments/assets/288130bf-54d1-4425-a9ad-e158c803fc31)

(Demonstração dos campos)

![image](https://github.com/user-attachments/assets/45e214bd-5a91-4537-9f79-8e979000adfc)

- CarouselSlider: Cria um carrossel de itens, que no caso são os personagens.
- CarouselOptions: Configurações do carrossel:
- height: Ajusta a altura do carrossel para 80% da altura da tela.
- enlargeCenterPage: Aumenta o item central no carrossel.
- autoPlay: Faz o carrossel rodar automaticamente.
- autoPlayInterval: Define o intervalo de 3 segundos entre a troca automática.
- aspectRatio: Define a proporção de largura/altura (16:9).
- viewportFraction: Faz com que o item atual ocupe 80% da largura.

![image](https://github.com/user-attachments/assets/66e08888-74ab-4110-acd4-bbe5033dfd9e)
![image](https://github.com/user-attachments/assets/76a7bebd-6e82-45bf-8baf-70f2e9eb55e3)

Cada item no carrossel é criado a partir de um personagem da lista. O map() transforma cada personagem em um widget usando Builder.
- Imagem do Personagem: Mostra a imagem usando Image.asset() com altura fixa de 250 pixels.
- Nome do Personagem: Exibe o nome em um texto estilizado com tamanho 20 e negrito.
- Descrição: Mostra a descrição do personagem em um Text centralizado.

Porém haveria de um problema, pois algumas descrições podem ser grandes, então foi adicionado o SingleChildScrollView para permitir que o conteúdo seja rolável, caso necessário, evitando overflow.