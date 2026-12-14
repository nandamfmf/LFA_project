F3 - Resto da divisão por 3: f(n) = n mod 3
 
Entrada: 1^(n+1)    Saída: 1^((n mod 3)+1)    (ex.: 11111 -> 11)
Ideia: apagar a entrada contando o resto nos estados e depois escrever resto+1 uns.
 
Blocos (cada um funciona como uma Turing Machine comum no JFLAP):
  contar   : 1^(n+1) -> um único símbolo que indica o resto
             cabeçote: início da entrada -> no símbolo escrito
               A : resto 0
               B : resto 1
               C : resto 2
  escrever : A, B ou C -> 1, 11 ou 111, sem lixo, cabeçote no 1º símbolo
             (cabeçote no A, B ou C ao entrar)
 
Símbolos auxiliares: A, B, C (resto 0, 1 e 2)
 
Como contar funciona:
  q0 apaga o primeiro 1 sem contar (n é codificado com n+1 uns).
  r0, r1 e r2 apagam os demais, girando r0 -> r1 -> r2 -> r0.
  No branco, o estado atual indica qual letra escrever.
 
principal.jff (contar é o estado inicial):
  [contar] --A, B ou C--> [escrever] --1--> fim (final)
 
  Todas as ligações leem e escrevem o mesmo símbolo, sem mover (S).
 
Testes:  1 -> 1    11 -> 11    111 -> 111    1111 -> 1    11111 -> 11
 