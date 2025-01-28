# 6.1 3D Modelling 



![image](https://github.com/user-attachments/assets/24ba4927-1f29-4787-bad1-22a63779083a)

# CONVEYOR BELT SUPPORT:

![Screenshot 2025-01-28 213554](https://github.com/user-attachments/assets/e0b851f1-c5dc-4b71-be52-18f1d9239dc0)

# CIRCULAR RING FOR SCOTCH AND YOKE MECHANISM:

![Screenshot 2025-01-28 213904](https://github.com/user-attachments/assets/b3f070fd-3bee-421d-a8cd-306726267fca)

# STAMPING UNIT:

![Screenshot 2025-01-28 213849](https://github.com/user-attachments/assets/e42f6fb2-d79c-4344-b5fe-08e345852024)

# BACK SUPPORT FOR SCOTCH AND YOKE MECAHNISM:

![Screenshot 2025-01-28 213817](https://github.com/user-attachments/assets/bbd3521b-05bb-47cd-846c-ce926c4efdb5)

# BASE:

![Screenshot 2025-01-28 213729](https://github.com/user-attachments/assets/ce8afb67-9077-4b17-a452-cd945b1a8b97)

# NYLON ROD:

![Screenshot 2025-01-28 214049](https://github.com/user-attachments/assets/2e4b2a6d-b164-40e3-a805-d908f53e279d)




# 6.2 Circuit diagram

![WhatsApp Image 2025-01-28 at 18 51 24_2ef72974](https://github.com/user-attachments/assets/4c16e872-bab5-4e85-bd59-999c89c3d185)


# 6.3 Flow chart


![image](https://github.com/user-attachments/assets/6bbd6a67-a465-4a66-9a69-b49f3755e527)
![WhatsApp Image 2024-12-02 at 14 06 51_98081890](https://github.com/user-attachments/assets/c38eae09-6187-47c3-b601-7362735b29bc)

![image](https://github.com/user-attachments/assets/b0ae4e6f-b178-422c-a964-170738abdab8)

![WhatsApp Image 2024-12-02 at 14 06 57_5ef0d6cd](https://github.com/user-attachments/assets/734a2527-d7f6-482a-8490-6775ba261894)


# 6.4Bills of materials (BOM)
![Screenshot 2025-01-28 180120](https://github.com/user-attachments/assets/8f2bdd40-341d-4284-a09b-795f0e610651)



# 6.5 Mechanisms and Resource specification

1. Conveyor Belt Mechanism

Overview:

A conveyor belt is used for transporting materials or objects from one point to another. It consists of a motor-driven belt that moves continuously over rollers.
Working Principle:

1. The DC motor rotates the drive pulley, which moves the conveyor belt.
2. Rollers support the belt and ensure smooth movement.
3. The speed and direction of the conveyor are controlled via a motor driver and Arduino.

Resource Specification:
Power Supply: 12V  adapter.
Speed Control: PWM via Arduino.
Load Handling: Calculate motor torque based on belt length and load weight.
2. Scotch Yoke Mechanism
The Scotch Yoke Mechanism converts rotary motion into linear reciprocating motion. It is used in compressors, shaping machines, and other devices requiring precise reciprocating motion.
Working Principle:
1. The crank rotates, powered by the motor.
2. The crank pin slides in the yoke slot, converting rotary motion into linear motion.
3. The yoke moves back and forth as the crank completes each revolution.

Resource Specification:

Power Supply: 12V  adapter for the motor.
Stroke Length: Determined by the crank radius.
Speed Control: Arduino PWM or mechanical speed reducer.












