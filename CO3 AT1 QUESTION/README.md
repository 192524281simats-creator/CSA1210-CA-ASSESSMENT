; QUESTION 1 - 8085
; Register Transfer and ALU Operations

MVI A, 19H        ; A = 19H (25)
MVI B, 0AH        ; B = 0AH (10)

; Register Transfer
MOV C, A          ; C <- A

; ADDITION
MOV A, C          ; A <- C
ADD B             ; A = A + B = 23H
MOV D, A          ; D = 23H

; SUBTRACTION
MOV A, C          ; A <- C
SUB B             ; A = A - B = 0FH
MOV E, A          ; E = 0FH

; AND operation
MOV A, C          ; A <- C
ANA B             ; A = A AND B
MOV H, A          ; H = 08H

; OR operation
MOV A, C          ; A <- C
ORA B             ; A = A OR B
MOV L, A          ; L = 1BH

HLT
