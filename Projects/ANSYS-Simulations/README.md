# ANSYS Simulation Practice

**Independent Engineering Practice | 2025**

## Overview

Independent exercises completed to develop familiarity with ANSYS Mechanical and Fluent workflows.

## Finite Element Analysis

- **Steady-State Thermal Analysis:** Evaluated heat transfer through a structural-steel block with prescribed boundary temperatures.
- **Static Structural Analysis:** Evaluated deformation and stress distribution in an aluminum L-bracket under load.

<table align="center">
  <tr>
    <td width="33%" align="center">
      <img src="https://github.com/user-attachments/assets/ba25c446-10d5-4731-b8d1-cc62a86a2e8b" width="100%" alt="Thermal Analysis">
      <br><em>Steady-state thermal analysis</em>
    </td>
    <td width="33%" align="center">
      <img src="https://github.com/user-attachments/assets/7087897d-40cb-481d-beee-74edcdf82632" width="100%" alt="Static Structural Analysis">
      <br><em>L-bracket structural analysis</em>
    </td>
    <td width="33%" align="center">
      <img src="https://github.com/user-attachments/assets/d8417f2c-c12f-4424-a885-5ec020bfa109" width="100%" alt="Cross-sectional stress distribution">
      <br><em>Cross-sectional internal stress distribution</em>
    </td>
  </tr>
</table>

## Computational Fluid Dynamics

Conducted two-dimensional ANSYS Fluent simulations of a **NACA 0008 airfoil** at multiple angles of attack. Compared pressure and velocity contours and examined changes in the near-wall flow field and separation behaviour.

### 0° and 16° Angle-of-Attack Comparison

**Pressure contours**

<table align="center">
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/7ffb0945-b7a1-47a4-b49f-a9f7b7e9e917" width="100%" alt="0 Degree Pressure Contour">
      <br><em>0° angle of attack</em>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/255da128-9391-47b9-9fb0-55f1863c6d95" width="100%" alt="16 Degree Pressure Contour">
      <br><em>16° angle of attack</em>
    </td>
  </tr>
</table>

**Velocity contours**

<table align="center">
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/4481600d-a857-4916-a843-ee0d6dc6cb8e" width="100%" alt="0 Degree Velocity Contour">
      <br><em>0° angle of attack</em>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/ac84d529-80be-495f-9782-86a85b646aad" width="100%" alt="16 Degree Velocity Contour">
      <br><em>16° angle of attack</em>
    </td>
  </tr>
</table>

**Near-wall flow comparison**

<p align="center">
  <img src="https://github.com/user-attachments/assets/a4e33115-3c70-4f6a-9172-1000be06332c" width="65%" alt="0 Degree Velocity Close-up">
  <br><em>0° angle of attack</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/86889339-bda4-4511-9eea-96da1eaaaeb3" width="65%" alt="16 Degree Velocity Close-up">
  <br><em>16° angle of attack</em>
</p>

## Simulation Results

<table align="center">
  <tr>
    <th>Angle of Attack (°)</th>
    <th>Velocity (m/s)</th>
    <th>Drag Force (N)</th>
    <th>Lift Force (N)</th>
  </tr>
  <tr align="center">
    <td>0</td><td>3</td><td>0.0543322</td><td>-0.00503302</td>
  </tr>
  <tr align="center">
    <td>4</td><td>3</td><td>0.0675573</td><td>0.70639</td>
  </tr>
  <tr align="center">
    <td>8</td><td>3</td><td>0.111271</td><td>1.41112</td>
  </tr>
  <tr align="center">
    <td>12</td><td>3</td><td>0.181823</td><td>2.08766</td>
  </tr>
  <tr align="center">
    <td>16</td><td>3</td><td>0.546522</td><td>2.01167</td>
  </tr>
</table>

## Project File

- [NACA 0008 Airflow Analysis (ANSYS Workbench)](NACA0008%20Airflow%20Analysis.wbpj)

---

[Return to Engineering Portfolio](../../README.md)
