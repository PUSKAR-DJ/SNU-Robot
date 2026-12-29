![SNU-Robot — Indoor Guide Robot](./snu_robot_banner.jpg)



# Staged Development Plan for an Indoor Guide Robot - SNU Robot
*(Inspired by the Intelligence Architecture of Robotic Vacuum Cleaners)*

---

## 1. Introduction

This document presents a staged development plan for an indoor guide robot designed to assist users in navigating a college campus. The robot adopts the intelligence architecture commonly used in robotic vacuum cleaners—such as incremental autonomy, sensor-based navigation, map awareness, and safety prioritization—while excluding cleaning-related hardware.

The development is divided into clearly defined stages. Each stage introduces a validated layer of intelligence while reusing the existing hardware platform, ensuring cost efficiency, reliability, and systematic progress.

---

## 2. Development Philosophy

- Incremental intelligence upgrades
- Validation at each stage before proceeding
- Budget-conscious hardware selection
- Preference for explainable algorithms over complex black-box solutions
- Separation of low-level control and high-level planning

---

## 3. Stage-wise Development Plan

---

### Stage 0: Mobile Base and Power System

**Objective:**  
To build a reliable mobile platform capable of controlled movement and sustained operation.

**Capabilities:**
- Manual motion control
- Forward, reverse, and in-place turning
- Stable power distribution
- Emergency stop functionality

**Hardware and Materials:**

| Component | Quantity | Approx. Cost (INR) |
|---------|----------|--------------------|
| ESP32 Development Board | 1 | 300 |
| Motor Driver (L298N / TB6612) | 1 | 200 |
| DC Geared Motors (12V, 100–150 RPM) | 2 | 600 |
| Wheels | 2 | 200 |
| Caster Wheel | 1 | 80 |
| Li-ion Battery Pack (3S, 18650 cells) | 1 | 450 |
| Battery Management System & Wiring | 1 | 150 |
| Buck Converter (12V to 5V) | 1 | 120 |
| Chassis (Plywood/Acrylic/Aluminium) | 1 | 300 |
| Fasteners, Wiring, Connectors | — | 200 |

**Estimated Stage Cost:** **INR 2700**

**Stage Completion Checklist:**
- [ ] Robot moves forward and backward smoothly  
- [ ] Robot turns accurately in place  
- [ ] Power system remains stable under load  
- [ ] Emergency stop functions correctly  

---

### Stage 1: Reactive Safety and Obstacle Detection

**Objective:**  
To prevent collisions and ensure basic operational safety in indoor environments.

**Capabilities:**
- Obstacle detection
- Automatic stop or avoidance behavior
- Priority-based safety logic

**Additional Hardware and Materials:**

| Component | Quantity | Approx. Cost (INR) |
|---------|----------|--------------------|
| Ultrasonic Distance Sensors | 3 | 300 |
| Emergency Stop Switch | 1 | 80 |
| Sensor Mounts / Brackets | — | 100 |

**Incremental Stage Cost:** **INR 480**  
**Cumulative Cost:** **INR 3180**

**Stage Completion Checklist:**
- [ ] Robot detects obstacles before collision  
- [ ] Robot stops or diverts safely  
- [ ] No unstable oscillation near obstacles  

---

### Stage 2: Controlled Motion and Orientation Awareness

**Objective:**  
To enable accurate distance tracking and angular control for structured navigation.

**Capabilities:**
- Accurate 90-degree turns
- Fixed-distance travel
- Improved trajectory repeatability

**Additional Hardware and Materials:**

| Component | Quantity | Approx. Cost (INR) |
|---------|----------|--------------------|
| Wheel Encoders | 2 | 200 |
| IMU (MPU6050) | 1 | 120 |
| Encoder Mounting Accessories | — | 100 |

**Incremental Stage Cost:** **INR 420**  
**Cumulative Cost:** **INR 3600**

**Stage Completion Checklist:**
- [ ] Robot performs accurate angular turns  
- [ ] Distance traveled matches encoder feedback  
- [ ] Orientation drift is within acceptable limits  

---

### Stage 3: Map Awareness and Localization

**Objective:**  
To enable the robot to identify its position within a known 2D indoor map.

**Capabilities:**
- Preloaded 2D floor map
- Zone awareness (corridors, rooms, restricted areas)
- Position estimation using sensor fusion

**Additional Hardware and Materials:**

| Component | Quantity | Approx. Cost (INR) |
|---------|----------|--------------------|
| Raspberry Pi (or equivalent) | 1 | 2500 *(optional)* |
| MicroSD Card (16–32 GB) | 1 | 300 |
| Communication Cables | — | 100 |
| Electronics Mounting Plate | — | 150 |

**Incremental Stage Cost:**  
- With Raspberry Pi: **INR 3050**  
- Using existing laptop/computer: **INR 550**

**Cumulative Cost:**  
- With Raspberry Pi: **INR 6650**  
- Without Raspberry Pi: **INR 4150**

**Stage Completion Checklist:**
- [ ] Robot position is correctly reflected on the map  
- [ ] No-go zones are respected  
- [ ] Minor localization errors are corrected during movement  

---

### Stage 4: Goal-Based Navigation and Guiding

**Objective:**  
To guide users from the current position to a selected destination.

**Capabilities:**
- Destination selection
- Path planning using a 2D map
- Waypoint-based navigation

**Algorithms:**
- A* path planning
- Waypoint execution with feedback control

**Additional Materials:**

| Item | Approx. Cost (INR) |
|----|--------------------|
| Floor layout references / printed maps | 100 |

**Incremental Stage Cost:** **INR 100**

**Stage Completion Checklist:**
- [ ] Robot reaches selected destination reliably  
- [ ] Planned paths avoid restricted areas  
- [ ] Navigation remains stable in corridors  

---

### Stage 5: Human Interface and Operational Safety Enhancement

**Objective:**  
To make the system user-friendly, safe, and suitable for public demonstration.

**Capabilities:**
- Touch-based user interface
- Display of room information
- Improved safety near humans

**Additional Hardware and Materials:**

| Component | Quantity | Approx. Cost (INR) |
|---------|----------|--------------------|
| Tablet or Smartphone (for UI) | 1 | 0–1500 |
| Mounting Hardware | — | 150 |
| Speaker Module (optional) | 1 | 150 |
| IR Cliff Sensors | 3 | 300 |
| Protective Bumper Material | — | 100 |

**Incremental Stage Cost:** **INR 700–2000**

**Stage Completion Checklist:**
- [ ] User can select destination without assistance  
- [ ] Robot behaves safely in human presence  
- [ ] System is stable during extended demonstration  

---

## 4. Final Cost Summary

| Development Level | Approx. Total Cost (INR) |
|------------------|--------------------------|
| Minimum functional guide robot | 4150 |
| Full guide robot without Raspberry Pi | 4800–5500 |
| Full guide robot with Raspberry Pi | 6500–8000 |

---

## 5. Conclusion

This staged development approach ensures that the indoor guide robot evolves in a structured, cost-effective, and academically sound manner. By adopting proven intelligence principles from robotic vacuum cleaners and tailoring them to indoor navigation and guidance, the system achieves reliability, clarity of design, and strong educational value.

Each stage can function as an independent milestone, making the project adaptable to varying time and budget constraints.

---
