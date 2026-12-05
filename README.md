
<h1 align="center">Automated Bolt Sorting System</h1>

<p align="center">
  <b>Mechanical Design · Mechatronics · Prototyping · Experimental Validation</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CAD-Onshape-008C45?style=flat-square">
  <img src="https://img.shields.io/badge/Field-Mechatronics-2563EB?style=flat-square">
  <img src="https://img.shields.io/badge/Project-Engineering%20Design-64748B?style=flat-square">
  <img src="https://img.shields.io/badge/Prototype-Experimental-B7791F?style=flat-square">
</p>

<p align="center">
  <a href="./Images/CAD_Assembly_1.png">
    <img src="./Images/CAD_Assembly_1.png" width="70%" alt="Final CAD assembly view 1">
  </a>
</p>

<p align="center">
  <i>Final CAD assembly — View 1</i>
</p>

<p align="center">
  <a href="./Images/CAD_Assembly_2.png">
    <img src="./Images/CAD_Assembly_2.png" width="70%" alt="Final CAD assembly view 2">
  </a>
</p>

<p align="center">
  <i>Final CAD assembly — View 2</i>
</p>

<p align="center">
  <a href="./CAD">3D Models</a> ·
  <a href="./Documentation">Engineering Report</a> ·
  <a href="./Videos">Video Demonstration</a>
</p>

---

## 01 | Project Overview

An automated mechanical system designed to sort M4, M6 and M8 bolts according to their nominal diameter and length.

The project integrates mechanical system design, CAD modelling, prototyping, manufacturing, system integration and experimental validation.

### Design Objectives

- Automatic bolt feeding and orientation
- Diameter and length classification
- Modular mechanical architecture
- Stable and controlled bolt movement
- Reduced manual intervention

---

## 02 | System Architecture

The system consists of four main functional stages: feeding, head-diameter sorting, length sorting and collection.

```mermaid
flowchart TD
    A[Feeding System] --> B[Head-Diameter Sorter]
    B --> C[M4 Length Sorter]
    B --> D[M6 Length Sorter]
    B --> E[M8 Length Sorter]
    C --> F[M4 Collection]
    D --> G[M6 Collection]
    E --> H[M8 Collection]
```

### Annotated System Views

<p align="center">
  <a href="./Images/Annotated_Assembly_1.png">
    <img src="./Images/Annotated_Assembly_1.png" width="75%" alt="Annotated assembly view 1">
  </a>
</p>

<p align="center">
  <i>System architecture and functional modules — View 1</i>
</p>

<p align="center">
  <a href="./Images/Annotated_Assembly_2.png">
    <img src="./Images/Annotated_Assembly_2.png" width="75%" alt="Annotated assembly view 2">
  </a>
</p>

<p align="center">
  <i>System architecture and functional modules — View 2</i>
</p>

---

## 03 | Mechanical Design & CAD

The mechanical system was developed using Onshape, with an emphasis on modularity, controlled bolt movement and functional integration.

### Engineering Design Principles

| Design Principle | Application |
| :--- | :--- |
| Modularity | Independent functional modules |
| Separation of Functions | Separate diameter and length sorting |
| Geometric Selection | Classification based on bolt dimensions |
| Guiding | Controlled bolt orientation and movement |
| Containment | Reduction of unintended bolt displacement |
| Adjustability | Optimization of geometric parameters |
| Damping | Stabilization of bolt motion |
| Error-proofing | Reduction of sorting and feeding errors |

### 3D CAD Models

The final assembly is available in STEP and STL formats for geometric inspection and engineering reference.

| Format | Purpose |
| :--- | :--- |
| STEP | Precise CAD geometry and assembly representation |
| STL | Mesh-based visualization and geometric inspection |

**[Explore the 3D CAD models](./CAD)**

---

## 04 | Physical Prototype & Demonstration

<p align="center">
  <a href="./Images/Prototype.jpeg">
    <img src="./Images/Prototype.jpeg" width="60%" alt="Physical prototype">
  </a>
</p>

<p align="center">
  <i>Manufactured and assembled physical prototype</i>
</p>

### System Demonstration

The demonstration videos present the operation of the physical prototype, including bolt feeding, mechanical sorting and collection.

**[Watch the demonstration videos](./Videos)**

---

## 05 | Experimental Validation

The physical prototype was evaluated through batch testing using bolts of different diameters and lengths.

### Evaluation Criteria

- Sorting accuracy
- Feeding reliability
- Mechanical stability
- Misclassification
- Jamming and retention

### Identified Challenges & Improvements

| Engineering Challenge | Improvement Direction |
| :--- | :--- |
| Module transition and alignment | Improve geometric alignment and guiding |
| Excessive bolt velocity | Improve motion control and damping |
| Feeding mechanism jamming | Optimize feeding geometry and clearance |
| Unintended bolt displacement | Improve containment and sorting stability |

Detailed experimental results, design iterations and engineering analysis are available in the project documentation.

**[View the engineering report](./Documentation)**

---

<!-- Personal contributions can be added here once confirmed. -->

## 06 | Tools & Technologies

| Category | Tools and Methods |
| :--- | :--- |
| CAD | Onshape, parametric 3D modelling |
| Mechanical Design | Mechanism design and system integration |
| Manufacturing | Prototyping and assembly |
| Validation | Experimental testing and performance evaluation |
| Engineering Methods | Concept development, design iteration and optimization |

---

## 07 | Project Resources

| Resource | Description | Access |
| :--- | :--- | :---: |
| CAD Models | STEP and STL assembly files | [View CAD](./CAD) |
| Documentation | Engineering report and experimental results | [View Report](./Documentation) |
| Images | CAD views and physical prototype | [View Images](./Images) |
| Videos | System operation and demonstration | [Watch Videos](./Videos) |

---

<p align="center">
  <a href="https://github.com/HyperNyA2">← Back to Engineering Portfolio</a>
</p>
