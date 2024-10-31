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

_(Guilherme Matos de Oliveira)_

## Tela Empresa
(Matheus Seabra Mazucato)

## Vídeo do Aplicativo