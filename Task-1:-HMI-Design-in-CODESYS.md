## **Task 1: HMI Design in CODESYS**

### **2.1 Logic Circuit Design**

We have three sensors to detect the water level in the tank:

- **`B1`**: bottom sensor (low level)
- **`B2`**: middle sensor (correct level)
- **`B3`**: top sensor (high level)

There are also **Start** and **Off** inputs (in some diagrams labeled `SystemStart` and `SystemOff`).

We display output states with LEDs:

- **`H1`**: **Fill level correct** (B1 & B2 active, but not B3)
- **`H2`**: **Fill level too low** (only B1 is active)
- **`H3`**: **Fill level too high** (B1, B2, and B3 are active)
- **`H4`**: **Tank empty** (none of the sensors are active)
- **`H5`**: **Error** (any combination that shouldn’t physically happen, e.g. B3 is on while B1 is off)

### **2.2 Ladder Diagram**

Below is a simplified version of our ladder logic (in textual form). In CODESYS, each rung is represented graphically:

```
(* H1: correct level *)
|----[ B1 ]----[ B2 ]----[/ B3 ]----( H1 )

(* H2: too low *)
|----[ B1 ]----[/ B2 ]----[/ B3 ]----( H2 )

(* H3: too high *)
|----[ B1 ]----[ B2 ]----[ B3 ]----( H3 )

(* H4: tank empty *)
|----[/ B1 ]---[/ B2 ]---[/ B3 ]----( H4 )

(* H5: error states *)
(* E.g. B3 = TRUE but B1 = FALSE => error *)
|----[ B3 ]----[/ B1 ]------------( H5 )
|----[ B3 ]----[/ B2 ]------------( H5 )
|----[ B2 ]----[/ B1 ]------------( H5 )

```

> Note: Your actual rungs might be slightly different or more detailed, especially if you have a SystemStart and SystemOff rung controlling the entire process.
> 

### **2.3 HMI Setup in CODESYS**

1. **Variables**: Declared globally (e.g. `TankGVL`) or in your `PLC_PRG`. Example:
    
    ```pascal
    VAR_GLOBAL
        B1, B2, B3 : BOOL;
        H1, H2, H3, H4, H5 : BOOL;
    END_VAR
    
    ```
    
2. **Visualization**:
    - Created a new visualization screen named `Tank_HMI`.
    - **Buttons** (Push Buttons) to toggle `B1`, `B2`, `B3`, or `SystemStart`/`SystemOff`.
    - **LED indicators** or shapes (rectangles/ellipses) with dynamic colors linked to `H1`–`H5`.

In many cases, CODESYS tries to load default SVG images for switches and lamps. If you get **warning messages** about failing to load images, you can use basic shapes with dynamic color properties instead.