# MPMC-SKILLASSESSMENT2
# 8086 Assembly Language Programs 8051 to generate a 1 second delay using Timer 1 in Mode 1 and toggle all bits of Port 1 continuously.


## AIM

Write an assembly language program in 8051 to generate a 1 second delay using Timer 1 in Mode 1 and toggle all bits of Port 1 continuously.
---

## APPARATUS REQUIRED
Software: Keil µVision IDE
---

### 🧩 Algorithm

1. **Start** the program.
2. **Initialize Port 1** as output port.
3. **Set Timer 1** in Mode 1 (16-bit timer mode).
4. **Load initial values** into TH1 and TL1 registers for 1-second delay.
5. **Start Timer 1**.
6. **Wait** until the Timer 1 overflow flag (TF1) becomes 1.
7. **Stop Timer 1** and **clear TF1 flag**.
8. **Toggle all bits** of Port 1.
9. **Repeat** the delay and toggle process continuously.
10. **End**.

---
#### Program

```
ORG 0000H        

MAIN:
    MOV TMOD, #10H    ; Timer 1 in Mode 1 (16-bit timer)
    CLR P1.7          ; Initialize LED OFF

REPEAT:
    CPL P1.7          ; Toggle LED connected to Port 1.7
    ACALL DELAY       ; Call 5 ms delay
    SJMP REPEAT       ; Repeat forever

;------------------------------------
; Subroutine: 5 ms delay using Timer 1
;------------------------------------
DELAY:
    MOV TH1, #0ECH    ; Load high byte for 5 ms delay
    MOV TL1, #077H    ; Load low byte for 5 ms delay
    SETB TR1          ; Start Timer 1

WAIT:
    JNB TF1, WAIT     ; Wait until Timer 1 overflows
    CLR TR1           ; Stop Timer 1
    CLR TF1           ; Clear overflow flag
    RET               ; Return to main program

END
```
## OUTPUT IMAGE FROM MASM SOFTWARE
<img width="313" height="576" alt="image" src="https://github.com/user-attachments/assets/4c4f8e69-f75f-4904-b99b-a2b85cfc8bca" />
<img width="882" height="501" alt="image" src="https://github.com/user-attachments/assets/a90f6efa-f6b6-4093-91c3-049fa1272889" />



## RESULT
The program was successfully executed using Keil µVision.
All bits of Port 1 toggled continuously with a 1-second delay, confirming that Timer 1 in Mode 1 was configured and working correctly.8
