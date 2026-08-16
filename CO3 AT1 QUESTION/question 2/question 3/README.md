; ============================================================
; QUESTION 3
; 8085 - 5 STAGE INSTRUCTION PIPELINE SIMULATION
; FETCH -> DECODE -> EXECUTE -> MEMORY -> WRITE-BACK
; ============================================================
;
; PROGRAM:
;   Add two numbers
;   Perform subtraction
;   Store intermediate results
;
; INPUT:
;   2050H = 05H
;   2051H = 03H
;
; OUTPUT:
;   2052H = Addition Result
;   2053H = Subtraction Result
;
; ============================================================

        LDA 2050H       ; I1: FETCH -> DECODE -> EXECUTE
        MOV B,A          ; I2: FETCH -> DECODE -> EXECUTE

        LDA 2051H       ; I3: FETCH -> DECODE -> EXECUTE
        MOV C,A          ; I4: FETCH -> DECODE -> EXECUTE

; ------------------------------------------------------------
; ADDITION
; ------------------------------------------------------------

        MOV A,B          ; I5
        ADD C            ; I6
        STA 2052H        ; I7
                         ; Memory stage -> Write-back

; ------------------------------------------------------------
; SUBTRACTION
; ------------------------------------------------------------

        MOV A,B          ; I8
        SUB C            ; I9
        STA 2053H        ; I10
                         ; Memory stage -> Write-back

; ------------------------------------------------------------
; STOP PROGRAM
; ------------------------------------------------------------

        HLT
