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

**
**Classe Biogragia**

![image](https://github.com/user-attachments/assets/08fc8a4b-6cca-414e-a5ef-fbe1f5c85e5f)

Classe Biografia: Define a estrutura de dados para armazenar informações da biografia, com as propriedades nome, descricao e imagem.
**
**Lista**
![image](https://github.com/user-attachments/assets/b9822dfc-43e9-4f99-9b30-0dd70e2497b5)


Contém uma lista de objetos do tipo Biografia, com dados que representam diferentes momentos e realizações na vida de Kojima. Cada objeto possui:
* nome: o título da seção biográfica.
* imagem: o caminho para a imagem associada ao evento.
* descricao: um texto descritivo com informações sobre o momento ou conquista do Kojima.
**

![image](https://github.com/user-attachments/assets/10f7cc2f-56ad-42ce-b5df-6a5244f945ef)

* Scaffold: É o contêiner principal da tela, que define a estrutura e o layout.
* AppBar: Título centralizado "Biografia", com fundo marrom escuro (Color(0xff5a1e06)).
Botão de voltar (leading), que retorna o usuário à tela anterior.
* Stack: Organiza os widgets de fundo e lista.
* Imagem de Fundo: Ocupa toda a tela com Positioned.fill e BoxFit.cover usando a imagem fundomenu.png.
**

![image](https://github.com/user-attachments/assets/49399dc1-cd6b-432d-b0cb-0e5fc903e6c0)

* ListView.builder: Gera uma lista de widgets com base nos itens da lista biografia.

**

 ![image](https://github.com/user-attachments/assets/7e03aa11-21bf-4fa7-a636-5112e781ce2b)

 * *  Cada item inclui:
   * * Imagem:Exibida dentro de um Container com bordas arredondadas e uma borda preta para destaque. A imagem é cortada em um retângulo arredondado (ClipRRect).

**

![image](https://github.com/user-attachments/assets/7cd2043a-3e67-4b27-9526-d857d32a55c1)

   * * Nome: Exibe o título de cada seção biográfica com uma fonte branca, tamanho 24 e negrito.


**

![image](https://github.com/user-attachments/assets/1e1ff37f-c0d8-433b-bffa-a9b91c65822e)

   * * Descrição: Exibida em um Container com fundo cinza escuro (Colors.grey[800]) e bordas arredondadas.
 Texto justificado para melhor leitura, com estilo de fonte branco e tamanho 16.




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
![image](https://github.com/user-attachments/assets/9b3186be-75ba-49bf-9de6-7aeef7399435)
![image](https://github.com/user-attachments/assets/2cf9c784-1327-4ee2-a14d-8a26e7e6b03e)

***
**Classe Empresa**

![image](https://github.com/user-attachments/assets/b08e5a01-c761-4120-bade-faeeb3440a69)

A classe Empresa é um modelo de dados para armazenar informações sobre empresas.

Cada instância de Empresa possui três propriedades:

 - nome: o nome da empresa.
 - descricao: uma breve descrição sobre a empresa.
 - img: o caminho para a imagem que representa a empresa.

Construtor: Empresa() inicializa essas propriedades com dados específicos.

***
![image](https://github.com/user-attachments/assets/9cf735f2-8131-4545-998d-742d1b74f1fa)


empresa é uma lista de objetos do tipo Empresa, contendo todos os dados necessários para exibir cada empresa na tela. Cada entrada na lista representa uma empresa com suas propriedades (nome, descricao, img).

***

![image](https://github.com/user-attachments/assets/cee144f9-7c7e-4ed5-ba31-92e3955ed421)

**Scaffold e AppBar**

*  Scaffold: É o contêiner principal da tela, organizando o layout geral.<br>
*  AppBar: Define o título “Empresa” ao centro, com a cor de fonte preta.<br>
*  Botão de voltar: Ícone de seta que retorna para a tela anterior, utilizando Navigator.pop(context).<br>
*  Cor de fundo: Um tom de marrom escuro (Color(0xff5a1e06)) estiliza a AppBar.<br>

***

![image](https://github.com/user-attachments/assets/c3807e92-6323-4338-81ec-d0dbd039c2b0)

Stack e Imagem de Fundo

* Stack: Permite sobrepor widgets. Neste caso, é usada para posicionar uma imagem de fundo abaixo do ListView.builder.<br>
* Imagem de Fundo: O Positioned.fill cobre toda a tela, ajustando a imagem com BoxFit.cover para preencher a tela completamente.<br>

***

![image](https://github.com/user-attachments/assets/4be40701-63ef-4bc7-b5cd-e38d9f5f9e5c)

* O ListView.builder gera uma lista de widgets com base na quantidade de elementos em empresa<br>

***

![image](https://github.com/user-attachments/assets/3a3fc21d-e8cb-449d-884f-8e914457b1c0)

**Imagem da Empresa**

* Container: Envolve a imagem com bordas arredondadas e uma borda preta.<br>
* ClipRRect: Aplica um efeito de bordas arredondadas à imagem.<br>

***

![image](https://github.com/user-attachments/assets/faa7204c-1226-49c9-a05c-817f5a7f8ca1)

**Nome da Empresa**

* Exibido logo abaixo da imagem, centralizado, em fonte branca e negrito.

***

![image](https://github.com/user-attachments/assets/4dc2f44c-5481-4136-a05f-be8942f7f492)


**Descrição da Empresa**

* Container: Exibe a descrição com um fundo cinza escuro (Colors.grey[800])<br>
* O texto é justificado, proporcionando uma leitura mais clara.<br>


(Matheus Seabra Mazucato)

## Vídeo do Aplicativo