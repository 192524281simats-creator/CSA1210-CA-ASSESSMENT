; QUESTION 4 - 8085
; PIPELINE HAZARD SIMULATION
; Data Hazard, Control Hazard, Structural Hazard
; Stalling, Forwarding and Branch Handling

        MVI A,05H
        MOV B,A

        MVI C,03H

; DATA HAZARD
        MOV A,B
        ADD C
        MOV D,A

; STALLING
        NOP
        NOP

        MOV E,A

; CONTROL HAZARD
        MVI A,01H
        CPI 01H
        JZ TARGET

        MVI B,00H
        MVI C,00H

TARGET:

; BRANCH HANDLING
        MVI H,08H
        MVI L,03H

; STRUCTURAL HAZARD
        MOV A,H
        NOP
        MOV B,A

; STORE RESULTS
        STA 2050H

        MOV A,L
        STA 2051H

        HLT
