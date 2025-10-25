# OpenROAD-flow-setup-and-floorplan-and-placement
This week’s focus transitions from individual transistor-level circuits to the automated backend implementation of a complete digital design. The OpenROAD Flow Scripts environment is being established as the foundation for this workflow.

The main goals are to carry out the initial two stages of the physical design process: floorplanning, which defines the chip’s core area and I/O boundaries, and placement, which organizes the standard cells to satisfy timing and area requirements. This marks the beginning of transforming the logical netlist into its physical layout representation.
# OpenROAD tool installation

This guide provides step-by-step instructions to install **OpenROAD** and set up its environment for automated physical design implementation.

---

## 🚀 Step 1: Clone the OpenROAD Repository

Begin by cloning the official OpenROAD GitHub repository using the `--recursive` flag to include all submodules.

```bash
git clone --recursive https://github.com/The-OpenROAD-Project/OpenROAD.git
cd OpenROAD
```
## Step 2: Install Dependencies
```
sudo ./etc/DependencyInstaller.sh -all
```

## Step 3: Create and Enter the Build Directory
```
mkdir build
cd build
```
## Step 4: Configure the Build with CMake
Run the following command to configure the build environment:
```
cmake ..
```

## Step 5: Compile OpenROAD
Compile the OpenROAD binaries using make.

⚠️ Note: This step may take 1–2 hours depending on your system performance.
```
make 
```
## Step 6: Install OpenROAD
```
sudo make install
```

<img width="795" height="650" alt="Screenshot from 2025-10-24 15-57-34" src="https://github.com/user-attachments/assets/974c69fc-4536-49e7-a2b5-18fe3c2f93fa" />


<img width="795" height="650" alt="Screenshot from 2025-10-24 15-57-50" src="https://github.com/user-attachments/assets/08f91c30-9407-48de-9cf1-534e2472247a" />

This repository provides a detailed walkthrough of setting up and executing the early stages of the VLSI physical design flow using the open-source OpenROAD suite. The project serves as a bridge between transistor-level circuit design and full backend implementation, demonstrating how a logical netlist is gradually transformed into a physical layout.

🎯 Purpose and Learning Objectives

The aim of this work is to gain hands-on experience with the RTL-to-GDSII design process. By carrying out the initial steps of physical design, one develops a deeper understanding of how digital circuits are physically implemented on silicon.

Key learning outcomes include:

Understanding how design constraints such as timing and area are applied before the routing stage.

Exploring the process of standard cell placement — how cells are arranged to balance multiple design goals like delay, area, and congestion.

Analyzing how early layout decisions influence the final chip’s performance, timing, and manufacturability.

🧩 Implemented Flow Stages

The process begins by setting up the OpenROAD Flow Scripts, followed by executing two fundamental stages:

1. Floorplanning

This stage defines the chip’s core dimensions, allocates regions for macros, and positions I/O pins. It also establishes the power delivery network (PDN) framework that ensures power is efficiently distributed across the design.

2. Placement

After the floorplan is established, standard cells from the synthesized gate-level netlist are placed in designated rows. Placement algorithms optimize wirelength and timing to minimize delay and signal congestion, preparing the layout for later routing stages.

⚙️ Physical Design Implementation: Floorplan & Placement

To launch the physical design flow in OpenROAD, several key input files are required:

Gate-Level Netlist (.v): Generated from synthesis; describes the circuit as interconnected standard cells.

SDC File (.sdc): Defines the timing constraints, including clock periods, I/O delays, and false paths.

Technology Files:

LEF (Library Exchange Format): Provides abstract physical information for standard cells and macros.

LIB (Liberty): Contains detailed timing and power characterization for those cells.

🧪 Sample Design

For learning purposes, the Nangate45 technology library (available in the test directory) is used as the reference design. It includes the required LEF and LIB files for practicing floorplanning and placement in the OpenROAD flow.

<img width="795" height="650" alt="Screenshot from 2025-10-25 20-06-30" src="https://github.com/user-attachments/assets/360951a0-0e0f-4641-b3eb-ae081dd66c5c" />

Now the following file is the tcl script to implement the tool steps

<img width="795" height="650" alt="Screenshot from 2025-10-25 20-07-19" src="https://github.com/user-attachments/assets/8d472200-2623-44f1-aa63-27acb0694595" />

and the next picture is also a tcl script which has the script of the entire physical design process, sourcing this file into openroad will finish entire physical design.

<img width="795" height="650" alt="Screenshot from 2025-10-25 20-08-25" src="https://github.com/user-attachments/assets/13c9feed-c081-4b8c-8346-1f22765dce97" />

Since we want only floor planning and placement , we have updated the tcl script shown firstly and also make 4 new tcl script which are sourced into this . The 4 new tcl scripts are uploaded above for reference. The core and die area dimension are also part of this tcl file


<img width="1920" height="923" alt="Screenshot from 2025-10-25 21-43-16" src="https://github.com/user-attachments/assets/a04a6c0c-1c63-425b-bda6-36a2d1860dff" />

<img width="1920" height="923" alt="Screenshot from 2025-10-25 21-43-08" src="https://github.com/user-attachments/assets/498cb55c-80d0-479f-b093-45d02549c7fe" />

<img width="1920" height="923" alt="Screenshot from 2025-10-25 21-43-57" src="https://github.com/user-attachments/assets/23e4a3c0-82a1-4f6b-8e1b-1fb5589b335c" />
