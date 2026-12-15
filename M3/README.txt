M3 - Quadrado de um inteiro (f(z) = z^2)

Ideia geral:
Recebe um inteiro z codificado como (+ ou -)1^|z|, converte a entrada para o par
(|z|, |z|) em unario (1^{|z|+1}#1^{|z|+1}) por meio do bloco preparar_quadrado e
reutiliza integralmente os blocos da multiplicacao (M1) para computar |z| * |z| = z^2,
encerrando com 1^{z^2 + 1} na fita e cabecote no simbolo mais a esquerda.

Blocos:
 preparar_quadrado : (+|-)1^k        -> 1^{k+1}#1^{k+1}   cabecote: inicio (sinal) -> inicio (1o '1')
 preparar          : A#B            -> A#B#1             cabecote: inicio -> inicio (1o '1')
 marcar            : A#B#R          -> marca um 1 de A com X
                     saida "mais"   : cabecote no 1o '#'              (estado final q_mais)
                     saida "ultimo" : A restaurado, cabecote no BRANCO a esquerda de A (q_ultimo)
 copiar_B          : (cabecote no 1o #) acrescenta n uns a R, B restaurado; cabecote no 1o #
 voltar            : (cabecote no 1o #) vai ate o 1o simbolo de A (que e X)
 limpar            : X^m 1 # B # R  -> 1^(m*n+1), sem lixo, cabecote no 1o simbolo

Simbolos auxiliares: X (1 de A ja marcado/copiado), Y (1 de B ja copiado), G (lixo a apagar), Z (marcador na limpeza)

principal.jff (blocos embutidos, preparar_quadrado e o estado inicial):
 [preparar_quadrado] --1--> [preparar] --1--> [marcar] --#--> [copiar_B] --#--> [voltar] --X--> [marcar]
 [marcar] --(branco)--> [limpar] --1--> qf (final)