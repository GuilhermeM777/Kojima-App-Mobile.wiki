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


### Link do Prototipo
https://www.figma.com/design/FpFBrhV7gOib21e6eEC1jN/Hideo-Kojima---Prototipo?node-id=0-1&t=8H3dOvYjPG3lh9Ub-1