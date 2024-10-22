# Protótipo do Aplicativo 
Aqui estará armazenado o protótipo referente ao projeto. 

# Tela de Menu
![image](https://github.com/user-attachments/assets/9511b01e-376a-4fe7-90a6-78f40530df4f)

A primeira tela que irá se ver quando abrir a aplicação. 

## Widgets Utilizados
### **AppBar**
No topo, usamos uma AppBar simples com o título 'Hideo Kojima' e cor de fundo preta.
### **ClipRrect** 
Para a imagem central, ClipRRect com borderRadius deixa a imagem com bordas arredondadas. Isso dá a aparência de bordas suavizadas, como mostrado na imagem acima. 
### BottomNavigatorBar
A BottomNavigationBar é usada para criar a barra inferior com ícones interativos. O onTap permite que você implemente a navegação entre diferentes telas.

***

# Tela de Biografia 
![image](https://github.com/user-attachments/assets/6bffb6f7-540f-4fca-8df3-2d9b8a833b9f)


### AppBar 
A AppBar é a barra superior que aparece em muitas telas de aplicativos. Ela pode conter um título e ícones de ação, como a seta de voltar no seu caso.
Icon (seta de voltar): Para adicionar a seta, iremos usar a propriedade leading da AppBar, que permite colocar um ícone do lado esquerdo. Esse ícone vaiser clicável, e para isso, vamos usar o GestureDetector ou IconButton, que detectam toques.
### Column 
O Column organiza widgets em uma única coluna verticalmente. Como iremos exibir vários elementos (imagem, título, texto), usamos um Column para colocar tudo na ordem de acordo com o protótipo.
### Image.asset 
Para exibir imagens, iremos usar o Image.asset (quando a imagem está nos arquivos do projeto), para inserimos todas as imagens necessárias no nosso aplicativo. 
### Text 
O widget Text é usado para mostrar textos. Ele pode ser estilizado com diferentes fontes, tamanhos e cores, usando a propriedade style e TextStyle. E usaremos ele para estilizar nosso aplicativo e colocar as informações necessárias
### Container
O Container é um widget versátil que pode ser usado para criar caixas em torno de outros widgets, adicionar cor de fundo, bordas e espaçamentos. No nosso caso, vamos usá-lo para colocar as descrições dentro de um fundo cinza com bordas arredondadas, como na imagem.
### Padding e SizedBox
Para controlar os espaçamentos entre os elementos, usamos o Padding e o SizedBox. O Padding adiciona margem interna ou externa ao redor de um widget, e o SizedBox adiciona um espaço vazio com altura ou largura fixa entre os widgets.

### SingleChildScrollView 
Para que o conteúdo inteiro seja rolável.Como o conteúdo é maior que a tela, iremos usar o SingleChildScrollView para permitir que o usuário role a tela quando o conteúdo não couber.

***

## Tela de Jogos
![image](https://github.com/user-attachments/assets/a72dc688-542a-4620-a4ea-be95575a0e6b)

## Widgets Utilizados

### Widgets já explicados
- AppBar
- Container
- Image.Asset
- Text
- Padding 
- SizedBox
- SingleChildScrollView

### VideoPlayerController 
O VideoPlayerController é responsável por gerenciar a lógica de controle do vídeo, como carregar, reproduzir, pausar, e verificar o estado do vídeo.
#### Principais Funções
- Inicialização (initialize()): Para o vídeo ser reproduzido, o controlador precisa ser inicializado. Isso carrega o vídeo e define suas propriedades.
- Verificação de Estado: Com ele, podemos verificar se o vídeo está carregado (isInitialized), se está sendo reproduzido (isPlaying), entre outros -estados.
- Controles (play(), pause()): O controlador permite iniciar e pausar a reprodução do vídeo.
- AspectRatio: Controla a proporção da tela para que o vídeo seja exibido corretamente, preservando sua relação de largura/altura.

### VideoPlayer
O VideoPlayer é o widget responsável por renderizar o vídeo na tela. Ele precisa do controlador inicializado para funcionar.
- _controller.value.isInitialized: Verifica se o vídeo já foi carregado e está pronto para ser exibido.
  - Se verdadeiro, exibe o vídeo usando o VideoPlayer.
  - Se falso, exibe um CircularProgressIndicator, que mostra uma animação de carregamento enquanto o vídeo não está pronto.
- AspectRatio: O vídeo precisa de um aspecto proporcional correto para não ser distorcido. Usamos o aspecto da própria mídia
- VideoPlayer(_controller): O widget que de fato exibe o vídeo na tela. Ele está associado ao controlador (_controller), que controla o estado do vídeo.

### ElevatedButton 
O ElevatedButton é um botão estilizado no Flutter, e aqui ele serve para alternar entre "play" e "pause" no vídeo.
- onPressed: Define o que acontece quando o botão é pressionado. Aqui, usamos o setState para alterar o estado do vídeo e atualizar o ícone.
   - Se o vídeo está sendo reproduzido (isPlaying), chamamos a função pause() do controlador para pausar.
   - Caso contrário, chamamos play() para começar/reiniciar a reprodução.
- Icon: O ícone do botão muda de acordo com o estado do vídeo.
   - Se o vídeo estiver tocando, o ícone do botão será de pausa (Icons.pause).
   - Se o vídeo estiver pausado, o ícone será de play (Icons.play_arrow).

***

## Tela da Empresa
![image](https://github.com/user-attachments/assets/d2ca9ae2-04de-4637-a4ee-dbfcef97d7cf)

## Widgets Utilizados

### Widgets já explicados
- AppBar
- Container
- Image.Asset
- Text
- Padding 
- SizedBox
- SingleChildScrollView

(Adicionar campo para colocar um link que leva diretamente para o site da kojima productions)

***
## Wiki para Classes, Atributos e Métodos
- <a href="https://github.com/GuilhermeM777/Kojima-App-Mobile/wiki/Widgets">
***

### Link do Prototipo
https://www.figma.com/design/FpFBrhV7gOib21e6eEC1jN/Hideo-Kojima---Prototipo?node-id=0-1&t=8H3dOvYjPG3lh9Ub-1