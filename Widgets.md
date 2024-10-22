# Widgets

## Widgets Utilizados 
- AppBar
- Image.Asset
- Text
- Container
- Padding
- SizedBox
- SingleChildScrollView
- VideoPlayerController
- VideoPlayer
- ElevatedButton

## Appbar
![image](https://github.com/user-attachments/assets/b471cfa4-ab74-4adf-b14f-c0329199c432)
- **title:** O título da barra, normalmente um widget Text. Pode ser qualquer widget, mas Text é o mais comum.
- **leading:** Um widget que fica na parte esquerda da barra, muitas vezes usado para mostrar um botão de volta. No exemplo, é um IconButton que exibe uma seta de volta.
- **backgroundColor:** Define a cor de fundo da barra superior.

## Image.Asset 
![image](https://github.com/user-attachments/assets/f2e474a5-d6fc-42ad-a2b8-ab59b5aa616a)
- **'assets/imagens/exemplo.png':** Caminho da imagem que está incluída nos assets do projeto.
- **width e height:** Definem a largura e a altura da imagem.
- **fit: BoxFit.cover:** Define como a imagem deve se ajustar ao espaço disponível. BoxFit.cover preenche a área sem distorcer a imagem, mas pode cortar as extremidades.

## Text
![image](https://github.com/user-attachments/assets/e5356a0d-404c-42f1-87d8-23857ca71b48)
- **style:** O estilo do texto, que inclui a cor, tamanho da fonte, peso (negrito, itálico), entre outros.
- **textAlign:** Define o alinhamento do texto dentro do espaço disponível (esquerda, centro, direita).

## Container
![image](https://github.com/user-attachments/assets/8bb98954-9b39-4d51-91c4-7eb24a4f4c5e)
- **padding:** Define o espaçamento interno do container, aqui com 10 pixels de distância de todas as bordas internas.
- **decoration:** Usado para aplicar estilos visuais ao container, como cores de fundo, bordas ou sombreamento. No exemplo, estamos aplicando um fundo cinza e bordas arredondadas.
- **child:** O conteúdo do container, que pode ser um ou vários widgets.

## Padding
![image](https://github.com/user-attachments/assets/dcb32330-68a0-4dda-be14-586f8e3d5d85)
- **padding:** Define o espaçamento ao redor do widget filho. Aqui usamos EdgeInsets.all(8.0) para adicionar 8 pixels de padding em todas as direções.
- **child:** O widget que será "envolto" pelo padding.

## SizedBox
![image](https://github.com/user-attachments/assets/67efcac7-8c25-4c70-8f14-85138346a7f4)
- **height:** Define a altura do SizedBox, criando um espaço vertical de 20 pixels.
- **width:** Caso queira criar espaço horizontal, pode usar o atributo width.

## SingleChildScrollView
![image](https://github.com/user-attachments/assets/9ecc1db2-32a0-4d68-987a-ccea5c9e56b8)
- **child:** Um único widget que será rolável, geralmente um Column ou ListView com vários itens.
- **Scroll Direction:** Por padrão, ele rola verticalmente, mas você pode alterar a direção com:
![image](https://github.com/user-attachments/assets/95a4e958-e923-4bfc-b280-919073a979d4)

## VideoPlayerController
![image](https://github.com/user-attachments/assets/68b9e69d-6501-4889-bc56-ad0ae3628643)
- **late:** A palavra-chave indica que a variável será inicializada depois. Isso é útil quando queremos que uma variável seja obrigatoriamente inicializada antes do seu uso, mas não podemos inicializá-la logo na declaração.

![image](https://github.com/user-attachments/assets/e72f70cc-9c27-404b-b876-e4047c0e5697)
- **VideoPlayerController.network:** Inicializa o controlador com a URL do vídeo que será carregado a partir da rede (um arquivo online). Outras opções incluem VideoPlayerController.asset para vídeos locais no app.
- **initialize():** Inicializa o controlador, preparando-o para começar a reproduzir o vídeo. Esta é uma função assíncrona, então usamos .then((_) { ... }) para garantir que quando o vídeo estiver pronto, o setState seja chamado e a tela seja atualizada.
- **setState(() {}):** Atualiza o estado da tela para refletir que o vídeo foi carregado. Isso força o Flutter a redesenhar a tela e exibir o vídeo quando estiver pronto.

## VideoPlayer
![image](https://github.com/user-attachments/assets/ce6098ea-80f6-47ed-b06f-21421dee2875)
- **_controller.value.isInitialized:** Antes de o vídeo ser exibido, precisamos garantir que ele foi carregado corretamente. Se o valor de isInitialized for verdadeiro, o vídeo será exibido.
- **AspectRatio:** Este widget garante que o vídeo seja exibido com as proporções corretas (largura e altura). Sem o AspectRatio, o vídeo poderia ser esticado ou distorcido. Aqui, usamos:

![image](https://github.com/user-attachments/assets/724b0495-2c63-4503-9702-8eb6968d10d2)

Isso ajusta a proporção do vídeo com base em seu tamanho original.
- **VideoPlayer(_controller):** O próprio widget que exibe o vídeo. Ele precisa do controlador (_controller) para saber o que exibir, por quanto tempo, e como reagir a eventos (como pause ou play).
- **CircularProgressIndicator:** Se o vídeo ainda não estiver carregado (ou seja, isInitialized for falso), mostramos um indicador de carregamento para informar ao usuário que o vídeo está sendo preparado.

## ElevatedButton
![image](https://github.com/user-attachments/assets/698a2678-7d30-4210-a4ee-57027ee24f7e)
- **onPressed:** Esta é a função que será executada quando o botão for pressionado. Aqui, usamos o setState para atualizar o estado do vídeo:
![image](https://github.com/user-attachments/assets/19c57e9a-2b9d-482c-8945-7a5394a96905)

Esta linha verifica se o vídeo está sendo reproduzido (isPlaying):
  - Se o vídeo estiver tocando, chamamos a função pause() para pausar o vídeo.
  - Caso contrário, chamamos play() para reproduzir o vídeo.
- **setState():** Ao chamar setState(), forçamos o Flutter a atualizar a interface, garantindo que o ícone do botão mude de acordo com o estado atual do vídeo (play ou pause).
- **Icon:** O botão tem um ícone que muda conforme o estado do vídeo:

![image](https://github.com/user-attachments/assets/d4a186d9-5965-46f5-8823-8e76da702a66)

  - Se o vídeo estiver sendo reproduzido, o ícone será Icons.pause.
  - Se o vídeo estiver pausado, o ícone será Icons.play_arrow.