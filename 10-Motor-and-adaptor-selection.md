## 7. Motor and Adapter Selection

### 7.1 Motor Sizing Calculations

The drawing arm is a lightweight 2-DOF planar mechanism used for pen plotting.  
Major loads include aluminium and acrylic arms, belt transmission, and a pen holder.  
A 4:1 belt reduction is used to increase torque and positioning accuracy.

#### Arm and Component Mass Estimation

**Blue Arm (Aluminium):**  
Length = 300 mm, Width = 20 mm, Thickness = 2 mm  
Volume = 0.3 × 0.02 × 0.002 = 1.2 × 10⁻⁵ m³  
Density of aluminium ≈ 2700 kg/m³  
Mass = 0.0324 kg ≈ **32 g**

**Red Arm (Acrylic):**  
Estimated mass ≈ **25 g**

**Pen holder and fasteners:**  
Estimated mass ≈ **30 g**

**Total moving mass:**  
≈ 87 g ≈ **0.087 kg**

---

#### Torque Requirement Calculation

Maximum torque occurs when the arm is fully extended.

Effective arm length ≈ 0.3 m  
Force due to gravity:  
F = m × g = 0.087 × 9.81 ≈ **0.85 N**

Required torque at joint:  
T = F × r = 0.85 × 0.3 ≈ **0.255 N·m**

Applying a safety factor of 1.5:  
T_required ≈ **0.38 N·m**

---



---

#### Motor Selection Justification

The selected motor is a **NEMA-17 stepper motor (STP-42H2003)** with:
- Rated holding torque ≈ **0.4 N·m**
- Rated current ≈ **2 A**
- Supply voltage = **12 V**

Since the available motor torque is significantly higher than the required torque, the motor operates well within safe limits.

**Therefore, the selected NEMA-17 stepper motor is suitable for the drawing arm application.**

---

### 7.2 Adapter Selection

The system uses **two stepper motors**, each driven by a DRV8825 motor driver.

#### Power Requirement per Motor
- Voltage = 12 V  
- Current (max) = 2 A  

Power per motor = 12 × 2 = **24 W**

#### Total Power Requirement
- Number of motors = 2  
- Total power = 24 × 2 = **48 W**

---

#### Adapter Specification Used
- Output voltage = **12 V**
- Output current = **2 A per adapter**
- Number of adapters = **2**

Each motor is powered by an independent 12 V, 2 A adapter, ensuring:
- Stable current supply
- Reduced thermal load
- Electrical isolation between axes

---

#### Adapter Selection Justification

- Adequate current capacity for stepper motors
- Prevents voltage drop during acceleration
- Improves reliability and motor performance
- Simple and cost-effective solution

**Hence, two 12 V, 2 A adapters are sufficient and appropriate for this drawing arm system.**