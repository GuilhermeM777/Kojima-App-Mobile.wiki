# Desenvolvimento do Projeto
Aqui estará armazenado o desenvolvimento completo do nosso projeto, incluindo as telas e os processos de desenvolvimento dela, com os códigos e suas explicações de funcionamento, e um vídeo completo do aplicativo funcionando corretamente.  

# Desenvolvimento das Telas 

## Tela Menu
![image](https://github.com/user-attachments/assets/f1b03c2f-eb52-41ed-85ec-899b3b7e7ca3)

### Classes 
![image](https://github.com/user-attachments/assets/02fd95c2-aca1-4560-b675-5af9e99270be)

- **Classe Menu:**


Esta classe representa um menu. Ela contém três propriedades:
  - titulo: o título do menu.
  
  - imagem: a imagem que será exibida (no caso, a foto de Hideo Kojima).
  
  - icones: uma lista de MenuItem, que representa as opções disponíveis no menu.


***

![image](https://github.com/user-attachments/assets/1f2a8035-d0d0-4c4c-b311-c6ec31918cff)

- **Classe MenuItem:**

Esta classe representa cada item do menu. Ela tem três propriedades:

  - label: o texto que será exibido ao lado do ícone.
  - icone: o ícone que representa a opção.
  - navegar: uma função que define o que acontece quando o item é clicado (navegação para outra tela).

***

![image](https://github.com/user-attachments/assets/0a13c9c3-821a-49d5-bf18-a595ea78c5f9)

- **Instância do Menu:**
Criamos uma instância do Menu chamada menu, onde definimos o título, a imagem e os itens do menu (Biografia, Jogos, Empresa). Cada MenuItem tem um rótulo, um ícone e uma função de navegação.

***
![image](https://github.com/user-attachments/assets/140bb74e-1ea2-46b6-abb0-c12e3d21d660)

- **Scaffold:**
O Scaffold é um layout básico que fornece estrutura para a tela. Aqui, definimos:
  - **AppBar:** Uma barra de aplicativo no topo com um fundo azul escuro, centralizando o título, que exibe o nome "Hideo Kojima".

***
![image](https://github.com/user-attachments/assets/f275f441-7120-466e-940b-df4cc73e9ac6)

 - **Stack:**
Usamos um Stack para sobrepor widgets. O primeiro filho é a imagem de fundo que ocupa toda a tela. O Positioned.fill permite que a imagem cubra todo o espaço disponível.

***
![image](https://github.com/user-attachments/assets/cb05b20a-db68-4fb7-8e5a-01fa5955bc74)
- **Imagem Centralizada:**
Dentro do Center, temos um Container que possui um preenchimento (padding) e uma borda arredondada preta.
Dentro deste container, usamos ClipRRect para aplicar bordas arredondadas à imagem de Kojima. A imagem é exibida com um tamanho fixo de 300x300 pixels e se adapta ao espaço disponível.

***
![image](https://github.com/user-attachments/assets/e00618c8-cd85-45da-a80e-226c203535ae)

- **Barra de Navegação Inferior:**
A BottomNavigationBar contém ícones e rótulos para cada item do menu. O fundo da barra é azul escuro. O onTap navega para a tela correspondente ao item selecionado.

_(Guilherme Matos de Oliveira)_

## Tela Biografia
(Matheus Seabra Mazucato)

## Tela Jogos
![image](https://github.com/user-attachments/assets/2bc25636-b212-465f-a371-deafcbc76530)

- **Classe Jogo**

![image](https://github.com/user-attachments/assets/34868963-b068-4faa-b0f9-84a8427776e5)

A classe Jogo é um modelo de dados que define como armazenar as informações de cada jogo.
- Cada instância de Jogo possui quatro propriedades:
  - _titulo:_ o nome do jogo.
  - _capa:_ o caminho da imagem do jogo, para exibir sua capa.
  - _descricao:_  uma breve descrição sobre o jogo.
  - _videoUrl:_ um link para assistir a um vídeo de gameplay do jogo.

- Construtor: Jogo() inicializa essas propriedades com dados específicos.

***
![image](https://github.com/user-attachments/assets/649f9239-ac61-4878-b4dd-b06050fc25cb)
- **Descrição:**
_jogos_ é uma lista de objetos do tipo Jogo, que contém todos os dados necessários para exibir cada jogo na tela.

Cada entrada na lista representa um jogo com suas propriedades (titulo, capa, descricao, videoUrl).

O conteúdo dessa lista será renderizado no ListView.builder, criando uma interface com detalhes de cada jogo.

***
![image](https://github.com/user-attachments/assets/c19733f9-9a15-4023-87a4-504517c1b899)

- **Scaffold e AppBar**
  - Scaffold: É o contêiner principal para a tela. Organiza o layout geral da aplicação.
- AppBar:
  - Define o título "Jogos" no centro, com a cor de fonte preta.
- **_Botão de voltar:_** O ícone de seta volta para a tela anterior com o comando Navigator.pop(context).
- **_Cor de fundo:_** Um tom de marrom escuro (Color(0xff5a1e06)) estiliza a AppBar.

***
![image](https://github.com/user-attachments/assets/dd8328e7-f61c-4f60-837c-65ed95e9b6b3)

- **_Stack:_** Permite sobrepor widgets. Neste caso, a imagem de fundo é posicionada abaixo do ListView.builder.
- **_Imagem_** de Fundo: O Positioned.fill cobre toda a tela, e a imagem é ajustada com BoxFit.cover.

***
![image](https://github.com/user-attachments/assets/e04fa088-fdfb-44a1-b082-6b777ec16954)

- **_ListView.builder:_** Gera uma lista de widgets, com base na quantidade de elementos na lista jogos.
- **_itemBuilder:_** Para cada item, renderiza a imagem, título, descrição e botão.

***
**Conteúdo de cada Jogo**
- **_Imagem do Jogo:_**
  - Container: Contém a imagem com bordas arredondadas e uma borda preta para destacar.
  - ClipRRect: Arredonda as bordas da imagem.

- **_Título do Jogo:_** 
Exibido logo abaixo da imagem, centralizado, com uma fonte branca e estilo negrito.

- **_Descrição do Jogo:_**
  - Container: Exibe a descrição com um fundo cinza escuro (Colors.grey[800]).
  - O texto é justificado para maior clareza na leitura.

- **_Botão de Gameplay:_**
  - Um ElevatedButton com o texto "Assistir Gameplay".
  - A lógica para abrir o vídeo no navegador será implementada em breve.


_(Guilherme Matos de Oliveira)_

## Tela Empresa
(Matheus Seabra Mazucato)

## Vídeo do Aplicativo