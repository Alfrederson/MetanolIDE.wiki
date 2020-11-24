# MetanOL

MetanOL é uma linguagem de programação simplificada baseada em Lua, Python, Holy-C, Pascal e algumas outras que eu não me lembro.

A lógica é familiar para quem já está familiarizado com outras linguagens, e simples o bastante para ser aprendida por usuários leigos.

O foco principal é a programação de plaquinhas baseadas em Arduino, então, há alguns recursos que foram pensados com o único intuito de facilitar o controle dos pinos de entrada e saída e eventos realizados em intervalos de tempo fixo.


     pino led = (13,OUTPUT,desligado)


Isso basta para acender o led do pino 13 de um Arduino Uno ou Mega. Utilizando os tipos especiais **pino** e **tictac** , o Hello World do mundo dos microcontroladores fica assim:


     pino led = (13,OUTPUT,desligado)
     tictac intervalo = (1000)
     loop:
       se intervalo.tic():
         led = 1-led
       fim
     fim


