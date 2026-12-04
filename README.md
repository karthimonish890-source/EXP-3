## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:Karthi M** | | **Reg. No.:26012370** | |
|---|---|---|---|
| **Date:02/12/26** | | **Batch / Section:26ODJ153** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram
<img width="1600" height="979" alt="WhatsApp Image 2026-12-02 at 1 22 53 PM" src="https://github.com/user-attachments/assets/b4f88af4-c2e8-4f16-ba53-2efabe45f9ab" />



### Tabulation 1: Truth table – direct connection

<img width="1599" height="1019" alt="WhatsApp Image 2026-12-02 at 1 24 04 PM" src="https://github.com/user-attachments/assets/8c70fdc6-cb96-4d6b-aca4-3c031012b17e" />

## B. CROSS CONNECTION

### Circuit diagram

<img width="1600" height="930" alt="WhatsApp Image 2026-12-02 at 1 25 09 PM" src="https://github.com/user-attachments/assets/957ee69b-704e-48ca-ac87-9273135fda56" />



### Tabulation 2: Truth table – cross connection
<img width="1600" height="1578" alt="WhatsApp Image 2026-12-02 at 1 27 15 PM" src="https://github.com/user-attachments/assets/71429b21-fb13-4fa8-bfa0-4bb485f9356d" />

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="917" height="566" alt="Screenshot 2026-12-02 133307" src="https://github.com/user-attachments/assets/6e468a8b-330c-4cf3-b962-38a6378e592e" />


### B. Cross connection – simulation

<img width="933" height="542" alt="Screenshot 2026-12-02 133317" src="https://github.com/user-attachments/assets/18ee60c7-a8f1-4aba-a105-559bdda1ee3f" />


## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
