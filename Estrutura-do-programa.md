### Ponto de entrada

Não existe um "main". O começo do programa é a primeira linha que possui alguma declaração ou instrução. Desta forma, o trecho a seguir:


     // programa vazio


É um programa válido.

### Comentários

Seguem a mesma convenção adotada por C, C++, JavaScript, Java, D e outras da mesma família:


      // isso é um comentário
      /* isso também é um comentário */
      /* um comentário pode ter
         várias linhas. */

### Instruções

O programa, nada sendo mais do que uma lista de instruções, é executado de cima para baixo:


     Serial.begin(115200)
     delay(1000)
     Serial.println("He he he!")
