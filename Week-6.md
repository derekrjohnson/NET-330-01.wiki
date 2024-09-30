# Lab 6-1 Static Nat
1. Configure default gateways on router 1
![image](https://github.com/user-attachments/assets/4ae033c4-8e0d-418a-ad06-81ba32b0f5b3)
2. Configure default gateways on router 0
![image](https://github.com/user-attachments/assets/8482ab3f-d52e-410e-ab8e-4390aa72fb2b)
3. Configure the static routes so that the routers can route between each other
![image](https://github.com/user-attachments/assets/9709bc08-39d3-4362-b867-591697348ff6)
4. Define which port is the inside half of the connection and which is the outside half of the connection
![image](https://github.com/user-attachments/assets/a605dc8d-decc-477e-8d18-5c3e5f5b3d3c)
5. Make the static rule
![image](https://github.com/user-attachments/assets/1d778931-6aa4-402f-95c1-0599d75128ed)<br>
This says that the 50.0.0.1 address will translate to to 10.0.0.2 and vice versus when going from internal to external.