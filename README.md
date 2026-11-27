# Hi, I'm Jihen Litim 👋
 
**Embedded AI Engineer, edge deployment.** I make neural networks run efficiently on resource-constrained hardware, from training in Python to optimized inference in C/C++.
 
- 💼 2 years as an embedded software engineer at **Capgemini Engineering** (2023–2025), on safety-critical avionics software (DO-178C)
- 🎓 M.Sc. in **Artificial Intelligence for Business**, Aivancity Paris (2026); thesis on energy-efficient model compression for microcontrollers
- 🛠️ Engineering degree in Electrical Engineering, ENSIT Tunis (2023)
- 🎯 Open to **Edge AI / embedded ML engineer** and **embedded software engineer** roles, available immediately
- 📍 Paris area, France
## 🔋 Featured projects
 
### Energy-efficient industrial anomaly detection on a microcontroller (M.Sc. thesis)
*Compressing an anomaly-detection model to run on an ARM Cortex-M4F microcontroller*
 
- Dense autoencoder trained on normal sounds only (**MIMII** dataset, industrial fans); reconstruction error is the anomaly score
- Compared **structured pruning, knowledge distillation and INT8 quantization**, with at most 5% relative F1 loss allowed
- Key finding: INT8 cuts Flash but *increases* RAM, while pruning is the only technique that reduces compute
- **Result: 13.7× less Flash (1,076 KB → 78 KB) for the STM32L4R5ZI (Cortex-M4F), within the accuracy budget**
- 🔗 [Repository](https://github.com/Litimjihen/Energy-efficient-TinyML-for-industrial-anomaly-detection)
### Neuromorphic gesture control for a Unitree Go2
*HackLab × BRISA Robotics Hackathon, Berlin, November 2026 · Durance AI challenge*
 
Show the robot dog a heart, and it answers with a heart. ❤️ A Prophesee event camera feeds a spiking neural network on an **AMD Kria KV260 FPGA** (under 0.2 ms per frame), and a ROS 2 bridge turns gestures into commands for the robot.
 
- **Team result:** 98.7% accuracy on four gestures from unseen people, with zero wrong reactions in our tests; the original benchmark went from 60.5% to 79.7% on the same board
- **My part:** training pipeline, network architecture comparison, and quantization-aware training experiments for the FPGA
- 🔗 [Repository](https://github.com/Litimjihen/go2-next-reflex) (fork of the [team repository](https://github.com/unbeschwert/go2-next-reflex))
## 📊 Other projects
 
- **[LoRa photovoltaic monitoring](https://github.com/Litimjihen/lora-pv-monitoring-stm32)** (CIPEM internship, 2023): STM32F407 + SX1278 at 433 MHz, timer-driven ADC sensing node and LoRa receiver, with visualization on ThingSpeak
## 🛠️ Tech stack
 
**Edge AI & model optimization:** quantization (post-training & QAT), pruning, knowledge distillation · CNN, RNN/LSTM, autoencoders, YOLO, spiking neural networks · PyTorch, TensorFlow, TensorFlow Lite, ONNX, X-CUBE-AI
 
**Embedded systems:** ARM Cortex-M (STM32), low-level C, real-time / bare-metal, STM32CubeIDE · FPGA (Kria KV260), ROS 2 · DO-178C · RTRT, Lauterbach TRACE32
 
**Programming & data:** Python, C/C++, Ada, Git · scikit-learn, Pandas, NumPy
 
## 📫 Contact
 
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/litim-jihen-a10ba7239/)
[![Email](https://img.shields.io/badge/-Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:litimejihen@gmail.com)
 
