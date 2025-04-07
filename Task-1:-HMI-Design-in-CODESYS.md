## **Task 1: HMI Design in CODESYS**

### **2.1 Logic Circuit Design**

- **Sensors**:
    - `B1` (bottom sensor)
    - `B2` (middle sensor)
    - `B3` (top sensor)
- **Outputs**:
    - `H1`: Fill level correct (B1 & B2 on, B3 off)
    - `H2`: Fill level too low (only B1 on)
    - `H3`: Fill level too high (B1, B2, B3 all on)
    - `H4`: Tank empty (all sensors off)
    - `H5`: Error (any physically impossible combination, e.g., B3 on but B1 off)

### **2.2 Ladder Diagram**

Below is a textual representation of the ladder logic:

![image](https://github.com/user-attachments/assets/6a87e951-052b-4458-9e79-65bae1faa633)
![image](https://github.com/user-attachments/assets/fe453a41-83dc-43ee-9baa-173df7578381)
![image](https://github.com/user-attachments/assets/b0e6f8e0-ec25-42aa-9deb-bbd7d6e9f0da)


### **2.3 HMI Setup and Configuration**

1. **Variable Declarations**:
    
![image](https://github.com/user-attachments/assets/d4cb84cd-e455-4d2d-aab8-97e32817e942)
    
2. **HMI Elements**:
    - **Push Buttons** (or toggles) for `B1`, `B2`, `B3`, and any system start/stop inputs.
    - **LED Indicators** or shapes with dynamic color for each output (`H1` through `H5`).
3. **Properties**:
    - Buttons are linked to the sensor variables (`B1`, `B2`, `B3`), either as momentary or toggle inputs.
    - Each indicator’s background color or visible property is tied to its corresponding output variable.