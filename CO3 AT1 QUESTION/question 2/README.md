; QUESTION 1 - 8086
; Register Transfer and ALU Operations

MOV AX, 0019H       ; AX = 25
MOV BX, 000AH       ; BX = 10

; Register Transfer
MOV CX, AX           ; CX <- AX

; ADDITION
MOV AX, CX
ADD AX, BX           ; AX = 35
MOV DX, AX           ; DX = 35

; SUBTRACTION
MOV AX, CX
SUB AX, BX           ; AX = 15
MOV SI, AX           ; SI = 15

; AND operation
MOV AX, CX
AND AX, BX           ; AX = 8
MOV DI, AX           ; DI = 8

; OR operation
MOV AX, CX
OR AX, BX            ; AX = 27
MOV BP, AX           ; BP = 27

HLT
