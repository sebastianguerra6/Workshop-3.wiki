## **Task 2: Validation Using OpenPLC**

### **3.1 OpenPLC Configuration**

The ladder logic is replicated in **OpenPLC**. Each sensor (`B1`, `B2`, `B3`) and each indicator (`H1`–`H5`) is mapped to an input or output. OpenPLC allows simulation or real hardware testing by assigning the variables to the correct pins.

### **3.2 I/O Table**

![image](https://github.com/user-attachments/assets/f2d2c991-00cc-462a-9c3f-0be4e5a0631c)

Example mapping for real hardware or the simulator:
### **3.3 Testing Procedures**

1. **Tank Empty**: B1, B2, B3 all OFF → `H4` should turn ON.
2. **Too Low**: Only B1 ON → `H2` ON.
3. **Correct**: B1 and B2 ON, B3 OFF → `H1` ON.
4. **Too High**: B1, B2, B3 all ON → `H3` ON.
5. **Error Case**: For instance, B3 ON while B1 is OFF → `H5` ON.

![image](https://github.com/user-attachments/assets/1892206f-1519-47c3-908c-0fbc6b85058a)






