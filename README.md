<h1 align="center"> Operating System Simulator (WPF Interface) </h1>

<p align="center">
  An <strong>Operating System Simulator</strong> with a graphical user interface developed in <strong>C# and WPF</strong>, allowing interactive visualization of the core subsystems of an OS.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

> ⚠️ **Important Usage Notes:**  
> This version features a visual interface. For processes to load and update properly:
> - **Load the TXT file twice** via the menu **Arquivo → Carregar Workload** (*File → Load Workload*).
> - To view newly created processes, go to **Simulação → Executar Ciclo** (*Simulation → Run Cycle*). Only after running a cycle will the new process appear correctly in the **Scheduler**, **Memory**, and **Final Report**.
> - This project **does not support creating new threads**, only processes.

---

## About the Project

This project implements an **Operating System Simulator** with a **WPF** graphical interface, allowing interactive visualization of how the main modules of an OS work:

- Process management
- Thread visualization
- CPU scheduling
- Memory management
- Input/Output (I/O) devices
- File System
- Detailed metrics and final report

The solution is divided into two main components:

- **SimuladorSOInterface** – WPF graphical user interface
- **SimuladorSOLogica** – Operating system core logic

---

## Solution Structure

**SimuladorSOInterface**  
Visual interface developed in **WPF**.

**SimuladorSOLogica**  
Contains all the simulator's core logic — the "OS kernel." Each directory represents a real Operating System module:
- **Processos** – Process lifecycle
- **Threads** – Internal structures
- **Escalonamento** – FCFS, Round Robin, Priorities
- **Memória** – Pages, frames, TLB, allocation policies
- **Entrada/Saída** – Simulated I/O devices
- **Sistema de Arquivos** – Directories and blocks
- **Métricas** – Calculation and final report generation

---

## ▶️ How to Use

1. Start the application.
2. Go to **Arquivo → Carregar Configuração** (*File → Load Configuration*).  
   ⚠️ **Load the TXT file twice.**
3. Run a simulation cycle via **Simulação → Executar Ciclo** (*Simulation → Run Cycle*).
4. Explore the tabs:
   - Processes
   - Scheduler
   - Memory
   - Input/Output (I/O)
   - File System
5. Generate the final report via **Métricas → Gerar Relatório** (*Metrics → Generate Report*).

---

## Screenshots and GIFs

The `SimuladorFinal` folder contains **5 images** and **3 GIFs** demonstrating the simulator's execution and screens.

![Main simulator screen](SimuladorFinal/img1.png)  
*Figure 1 — Main simulator screen.*

![File option](SimuladorFinal/img2.png)  
*Figure 2 — Loading the text file.*

![Simulation](SimuladorFinal/img3.png)  
*Figure 3 — Running a cycle to analyze a newly created process (process 14).*

![Settings](SimuladorFinal/img4.png)  
*Figure 4 — Simulator settings.*

![Metrics](SimuladorFinal/img3.png)  
*Figure 5 — Generating the report.*

### Animations (GIFs)

![Step-by-step execution](SimuladorFinal/Gif11.gif)  
*GIF 1 — Loading the text file.*

![Managing a process](SimuladorFinal/Gif12.gif)  
*GIF 2 — Adding and managing a new process.*

![Report](SimuladorFinal/Gif13.gif)  
*GIF 3 — Generating the report.*

---

## Project Objectives

This simulator was developed with the following goals:

- Demonstrate didactically and visually how the internals of an Operating System work.
- Implement a modular architecture similar to real-world systems.
- Enable experimentation and study of scheduling, memory, and I/O algorithms.
- Facilitate learning through menus and interactive simulation.

---

## Technologies Used

- **Language:** C#
- **UI Framework:** WPF (.NET)
- **Paradigm:** Object-Oriented Programming (OOP)
- **Architecture:** Modular multi-project solution

---

## How to Run the Project

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download) installed
- [Visual Studio](https://visualstudio.microsoft.com/) (recommended for WPF applications on Windows)

### Steps
1. Clone this repository:
   ```bash
   git clone [https://github.com/CarolineGrizante/SimuladorSO_Final.git](https://github.com/CarolineGrizante/SimuladorSO_Final.git)
   ```
2. Navigate to the project folder:
   ```bash
   cd SimuladorSO_Final
   ```
3. Open the `.sln` file in **Visual Studio** and press `F5` to build and run the project.
   *(Make sure `SimuladorSOInterface` is set as the Startup Project in Solution Explorer.)*

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
