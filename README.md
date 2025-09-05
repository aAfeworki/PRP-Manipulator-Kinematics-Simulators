# PRP-Manipulator-Kinematics-Simulators
Interactive Python-based simulators for the PRP (Prismatic–Revolute–Prismatic) manipulator, featuring forward kinematics with slider control, forward kinematics driven by inverse kinematics solutions, and an inverse kinematics simulator.



This repository provides interactive simulators for the PRP (Prismatic–Revolute–Prismatic) Manipulator, implemented in Python using `matplotlib`.  
It demonstrates both forward and inverse kinematics, making it an excellent resource for robotics education and research.



🚀 Features
- Forward Kinematics (Slider-Controlled) 
  Control the manipulator by adjusting the prismatic joint displacements and revolute joint angle using sliders.

![image alt](https://github.com/aAfeworki/PRP-Manipulator-Kinematics-Simulators/blob/main/FK_Simulator_for_PRP_manipulator_with_Slider.png?raw=true)

- Forward Kinematics (IK-Driven)
  Drive the manipulator using joint variables (lengths and angle) obtained from the inverse kinematics solver.

![image alt](https://github.com/aAfeworki/PRP-Manipulator-Kinematics-Simulators/blob/main/FK_Simulator_for_PRP_Industrial_Robot.png?raw=true)

- Inverse Kinematics Simulator
 Enter the equation of a curve on the User Interface to generate joint angles that position the manipulator’s end-effector. 

![image alt](https://github.com/aAfeworki/PRP-Manipulator-Kinematics-Simulators/blob/main/IK_Generator_for_PRP_manipulator_with_Simulator.png?raw=true)

![image alt](https://github.com/aAfeworki/PRP-Manipulator-Kinematics-Simulators/blob/main/IK_Generator_for_PRP_manipulator_with_Simulator%20User%20Interface.png?raw=true)


📂 Project Structure

PRP-Manipulator-Kinematics-Simulators
      FK_Simulator_for_PRP_manipulator_with_Slider.py
      FK_Simulator_for_PRP_Industrial_Robot.py
      IK_Generator_for_PRP_manipulator_with_Simulator.py
      README.md

---

🛠 Requirements
- Python 3.8+
- `numpy`
- `matplotlib`
- `tkinter`




▶️ Usage
Run any simulator with:

      FK_Simulator_for_PRP_manipulator_with_Slider.py

      FK_Simulator_for_PRP_Industrial_Robot.py

      IK_Generator_for_PRP_manipulator_with_Simulator.py


🎯 Applications

      Educational tool for understanding the kinematics of PRP manipulators.


      Ideal for robotics students, researchers, and enthusiasts.


      Provides a foundation for further work on dynamics, control, and trajectory planning.



📜 License
This project is licensed under the MIT License.

👨‍💻 Developed by Afework Alemu
