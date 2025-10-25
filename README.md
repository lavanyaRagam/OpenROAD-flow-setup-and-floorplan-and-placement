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

<img width="795" height="650" alt="Screenshot from 2025-10-25 20-06-30" src="https://github.com/user-attachments/assets/360951a0-0e0f-4641-b3eb-ae081dd66c5c" />

<img width="795" height="650" alt="Screenshot from 2025-10-25 20-07-19" src="https://github.com/user-attachments/assets/8d472200-2623-44f1-aa63-27acb0694595" />

<img width="795" height="650" alt="Screenshot from 2025-10-25 20-08-25" src="https://github.com/user-attachments/assets/13c9feed-c081-4b8c-8346-1f22765dce97" />

<img width="1920" height="923" alt="Screenshot from 2025-10-25 21-43-16" src="https://github.com/user-attachments/assets/a04a6c0c-1c63-425b-bda6-36a2d1860dff" />

<img width="1920" height="923" alt="Screenshot from 2025-10-25 21-43-08" src="https://github.com/user-attachments/assets/498cb55c-80d0-479f-b093-45d02549c7fe" />

<img width="1920" height="923" alt="Screenshot from 2025-10-25 21-43-57" src="https://github.com/user-attachments/assets/23e4a3c0-82a1-4f6b-8e1b-1fb5589b335c" />
