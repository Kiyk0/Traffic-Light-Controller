# 🚦 4-Way Traffic Light Controller (Verilog)

A Verilog HDL implementation of a smart 4-way intersection Traffic Light Controller. The design uses a **Hybrid Finite State Machine (FSM)**—Moore for traffic light outputs and Mealy for dynamic timer loading—to regulate traffic flow safely and efficiently based on real-time lane sensors.

---

## ✨ Key Features

- **Dynamic Green Light Extension:** Automatically extends the green phase when heavy/extended traffic is detected (`sensor_5th`).
- **Fair Rotation & Priority Startup:** Initializes from a safe `ALL_RED` state, prioritizes active lanes on startup (`North → East → South → West`), and cycles equitably through all four directions.
- **Safety-First Transitions:** Enforces fixed yellow transition phases and an `ALL_RED` reset state to prevent conflicting green signals.
- **Modular & Parameterized:** Easily configurable timing parameters for green, extended green, yellow, and red durations.

---

## ⚙️ System Specifications

### Ports

| Signal | Direction | Width | Description |
| :--- | :--- | :--- | :--- |
| `clk` | Input | 1-bit | System clock (recommended 5-second period) |
| `rst` | Input | 1-bit | Active-high asynchronous reset (forces `ALL_RED`) |
| `sensor_1th` | Input | 4-bit | Detects presence of traffic per lane (`[0]=N, [1]=E, [2]=S, [3]=W`) |
| `sensor_5th` | Input | 4-bit | Detects extended traffic to trigger longer green duration |
| `Light_north` | Output | 2-bit | North traffic light state |
| `Light_east` | Output | 2-bit | East traffic light state |
| `Light_south` | Output | 2-bit | South traffic light state |
| `Light_west` | Output | 2-bit | West traffic light state |

### Light Signal Encoding

| 2-Bit Value | Light Color |
| :--- | :--- |
| `2'b00` | 🔴 Red |
| `2'b01` | 🟡 Yellow |
| `2'b10` | 🟢 Green |

### Timing Parameters

| Parameter | Value (Clock Cycles) | Description |
| :--- | :--- | :--- |
| `DEFAULT_GREEN_TIME` | `9` | Standard green light duration |
| `EXTENDED_GREEN_TIME` | `18` | Extended green duration when both `sensor_1th` and `sensor_5th` are high |
| `YELLOW_TIME` | `2` | Fixed yellow transition duration |
| `RED_TIME` | `2` | Fixed all-red safety duration |

---

## 🔄 FSM Architecture

The controller operates across 9 states:

| State | Encoding | Active Output | Next State |
| :--- | :--- | :--- | :--- |
| `ALL_RED` | `4'b0000` | All lights Red | First active `sensor_1th` lane (defaults to `TLNG`) |
| `TLNG` | `4'b0001` | North Green | `TLNY` |
| `TLNY` | `4'b1001` | North Yellow | `TLEG` |
| `TLEG` | `4'b0010` | East Green | `TLEY` |
| `TLEY` | `4'b1010` | East Yellow | `TLSG` |
| `TLSG` | `4'b0100` | South Green | `TLSY` |
| `TLSY` | `4'b1011` | South Yellow | `TLWG` |
| `TLWG` | `4'b1000` | West Green | `TLWY` |
| `TLWY` | `4'b1100` | West Yellow | `TLNG` |

### State Diagrams

**Conceptual FSM Design**<br>
![Conceptual FSM Diagram](./Conceptual_FSM_Diagram.png)

**Synthesized FSM View**<br>
![Synthesized FSM Diagram](./Synthesized_FSM_Diagram.png)

---

## 🧪 Testbench & Simulation

The included testbench (`trafficLightController_tb`) verifies the controller across 7 scenarios using a 5-second clock period (`#2.5` toggle, `timescale 1s/1ms`):

1. **No sensors active:** Verifies default startup and rotation.
2. **Single lane active (North):** Validates standard green timing.
3. **Extended green (North):** Confirms green duration extends to 18 cycles when `sensor_1th[0]` and `sensor_5th[0]` are both high.
4. **Multiple lanes active (`4'b0011`):** Verifies fair rotation between active directions.
5. **Extended green on alternate lanes (`4'b1100` / `4'b1010`):** Tests dynamic timer loading across other directions.
6. **Heavy multi-lane traffic (`4'b1011`):** Validates priority and continuous cycling.
7. **Mid-operation reset:** Confirms immediate return to the safe `ALL_RED` state.

### Running the Simulation (Icarus Verilog)

```bash
# Compile the design and testbench
iverilog -o traffic_sim trafficLightController.v trafficLightController_tb.v

# Run the simulation
vvp traffic_sim
