# PDE4431_CW_RoboticPalletizing

## PDE4431 – Industrial Robot Palletizing System Design, Simulation and Programming

### Module Information
- **Author:** Syeda Mubashshira Yusuff
- **MISIS:** M01141910
- **Course:** MSc Robotics
- **Module:** Robot Manipulation
- **Module Code:** PDE4431
- **Institution:** Middlesex University Dubai
- **Term:** Fall 2026
- **Simulation / Programming Environment:** RoboDK / EPSON RC+ (as configured for the cell)
- **Application:** Dual-Line Automated Robotic Palletizing (Peanut & Cashew Nut Cartons)

### Coursework Overview
This repository/project contains the system design, simulation, programming, and performance evaluation work completed for the **PDE4431 CW1 Part 1** coursework. The task focuses on designing and simulating an automated robotic palletizing cell for a food manufacturing facility packaging **Peanut** and **Cashew Nut** cartons arriving from two separate conveyors (`Conveyor 1` and `Conveyor 2`) onto dedicated product pallets within a $5\text{ m} \times 5\text{ m}$ floor footprint and $6\text{ m}$ ceiling height.

### Production & Carton Specifications
- **Peanut Product Line:** $100\text{ g}$ packets at $30\text{ packets/min}$; box dimensions $300\text{ mm} \times 200\text{ mm} \times 105\text{ mm}$, empty weight $0.2\text{ kg}$, capacity $15\text{ packets/box}$.
- **Cashew Nut Product Line:** $200\text{ g}$ packets at $15\text{ packets/min}$; box dimensions $400\text{ mm} \times 400\text{ mm} \times 400\text{ mm}$, empty weight $0.5\text{ kg}$, capacity $15\text{ packets/box}$.
- **Operational Flow:** Dual-conveyor carton feed, product source identification, separate pallet stacking for Peanut and Cashew boxes, and cell guarding/safety integration.

### Implementation & Analysis Scope
- **Virtual Cell & Equipment:** Industrial robot selection, End-of-Arm Tooling (EOAT) selection, conveyor selection, pallet pattern design, and safety guarding within a $5\text{ m} \times 5\text{ m} \times 6\text{ m}$ cell.
- **Simulation & Programming:** Dual-line pick-and-place and palletizing sequences, frame/target definitions, approach/retract and transfer motions, and collision-free trajectory validation.
- **System Performance & Expansion:** Cycle time study (box detection, robot pick, lift/retraction, transfer motion, place operation, return motion), 8-hour shift throughput and utilization calculations, and a third product line expansion assessment.
- **Deliverables & Documentation:** Project package, program listing PDF, narrated demonstration video ($\le 5\text{ minutes}$), and project report covering sections 1–11.
