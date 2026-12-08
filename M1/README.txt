M1 - Multiplicacao  

Blocos (cada um funciona como uma Turing Machine comum no JFLAP):
 preparar  : A#B            -> A#B#1          cabecote: inicio -> inicio (em '1')
 marcar    : A#B#R          -> marca um 1 de A com X
             saida "mais"   : cabecote no 1o '#'              (estado final q_mais)
             saida "ultimo" : A restaurado, cabecote no BRANCO a esquerda de A (q_ultimo)
 copiar_B  : (cabecote no 1o #) acrescenta n uns a R, B restaurado; cabecote no 1o #
 voltar    : (cabecote no 1o #) vai ate o 1o simbolo de A (que e X)
 limpar    : X^m 1 # B # R -> 1^(m*n+1), sem lixo, cabecote no 1o simbolo

Simbolos auxiliares: X (1 de A ja usado), Y (1 de B ja copiado), G (lixo a apagar), Z (marcador na limpeza)

principal.jff (blocos embutidos, preparar e o estado inicial):
 [preparar] --1--> [marcar] --#--> [copiar_B] --#--> [voltar] --X--> [marcar]
 [marcar] --(branco)--> [limpar] --1--> qf (final)
 No JFLAP, as setas que saem de um bloco leem so o simbolo sob o cabecote; o bloco "sai"
 quando a maquina interna nao tem transicao para esse simbolo.
 (limpar.jff recebeu uma transicao extra em s1: branco -> branco,R, para poder iniciar num branco.)
