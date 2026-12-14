F1 - Sucessor ímpar do dobro: f(n) = 2n+1
 
Entrada: 1^(n+1)    Saída: 1^(2n+2)    (ex.: 11 -> 1111)
Ideia: copiar cada 1 da entrada para depois de um '#', ou seja, dobrar o bloco.
 
Blocos (cada um funciona como uma Turing Machine comum no JFLAP), com k = n+1:
  preparar : 1^k            -> 1^k#          cabeçote: início -> início (em '1')
  marcar   : X^i 1^(k-i) # 1^i  (fita não muda; pula os X)
               para em '1' : ainda há o que copiar
               para em '#' : todos os 1 já foram copiados
  copiar_B : (cabeçote no 1º '1' não marcado) troca por X e acrescenta um 1
             no fim; cabeçote nesse 1
  voltar   : (cabeçote no fim) vai até o 1º símbolo da fita (que é X)
  limpar   : X^k # 1^k      -> 1^(2k), sem lixo, cabeçote no 1º símbolo
             (cabeçote no '#' ao entrar)
 
Símbolos auxiliares: X (1 já copiado), # (separa os originais das cópias)
 
principal.jff (preparar é o estado inicial):
  [preparar] --1--> [marcar] --1--> [copiar_B] --1--> [voltar] --X--> [marcar]
  [marcar] --#--> [limpar] --1--> fim (final)
 
  Todas as ligações leem e escrevem o mesmo símbolo, sem mover (S).
  No JFLAP, as setas que saem de um bloco leem só o símbolo sob o cabeçote;
  o bloco "sai" quando a máquina interna para.
  O estado "fim" garante que limpar execute antes de a entrada ser aceita.
 