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
$MOD51                  
ORG 0000H
MAIN:
    MOV 90H, #0FFH      
    MOV 89H, #10H       
AGAIN:
    CPL 90H             
    ACALL DELAY_1S      
    SJMP AGAIN          
DELAY_1S:
    MOV R2, #20        
DELAY_LOOP:
    MOV 8DH, #3CH       
    MOV 8BH, #0B0H      
    SETB 8EH            
WAIT:
    JNB 8FH, WAIT       
    CLR 8EH             
    CLR 8FH             
    DJNZ R2, DELAY_LOOP 
    RET

END
```
## OUTPUT IMAGE FROM MASM SOFTWARE
<img width="373" height="565" alt="Screenshot 2025-10-29 111817" src="https://github.com/user-attachments/assets/6904cc4b-5b9e-4327-b6a4-b135f3b997eb" />
<img width="765" height="533" alt="Screenshot 2025-10-29 111754" src="https://github.com/user-attachments/assets/a3587fa7-e528-4bf3-9b6c-1881dc460772" />

## RESULT
The program was successfully executed using Keil µVision.
All bits of Port 1 toggled continuously with a 1-second delay, confirming that Timer 1 in Mode 1 was configured and working correctly.8
