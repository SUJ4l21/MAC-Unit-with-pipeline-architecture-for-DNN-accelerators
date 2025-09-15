# 🚀 Performance-Centric MAC Unit for DNN Accelerators

![Status](https://img.shields.io/badge/status-complete-green)
![Technology](https://img.shields.io/badge/technology-Digital%20Logic%20Design-blue)
![Architecture](https://img.shields.io/badge/architecture-Hyper--Pipelined-orange)

> A high-throughput, hyper-pipelined Multiply-Accumulate (MAC) unit designed to accelerate the core computations of Deep Neural Networks (DNNs).

**Team No.:** 2  
**Members:** Sujal Kumar Khandelwal (22BEC1209) | Mrinank Gaur (22BEC1258)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture and Design](#-architecture-and-design)
- [Simulation and Results](#-simulation-and-results)
- [Future Enhancements](#-future-enhancements)
- [References](#-references)

---

## 🧠 Overview

In the world of Artificial Intelligence, performance is paramount. Deep Neural Networks rely on billions of mathematical operations, with the **Multiply-Accumulate (MAC)** operation being the most fundamental. This project introduces a MAC unit architected specifically for the demands of DNN accelerators.

By implementing an aggressive **hyper-pipelining** technique, we break down the MAC operation into an ultra-efficient assembly line. This design significantly boosts **throughput**, allowing the accelerator to process vast amounts of data in parallel, which is critical for tasks like real-time inference and training large models.

### ✨ Key Features

-   **High Throughput:** Designed to process multiple operations concurrently for maximum computational density.
-   **Hyper-Pipelined Architecture:** Divides the workload into fine-grained stages to keep the hardware constantly active.
-   **DNN-Optimized:** The core `(A×B) + (C×D)` structure is perfect for vector dot-product operations found in neural network layers.
-   **Scalable Design:** The architecture can be scaled by adding more parallel MAC units to handle larger models.

---

## 🛠️ Architecture and Design

The unit is designed from fundamental logic blocks to execute a parallel MAC operation:
$$\text{Output} = (\text{Input}_1 \times \text{Input}_2) + (\text{Input}_3 \times \text{Input}_4)$$

### Block Diagram


> The block diagram illustrates the flow of data through the parallel multipliers, pipeline registers, and the final adder.

---

### Hyper-Pipelining Stages

Our design partitions the calculation into a four-stage pipeline, ensuring that every part of the circuit is utilized in each clock cycle.

1.  **➡️ Stage 1: Operand Fetch**
    -   Inputs and weights are fetched from memory and loaded into the initial registers.

2.  **✖️ Stage 2: Parallel Multiplication**
    -   Two dedicated 4-bit array multipliers compute the products (`Input1 × Input2` and `Input3 × Input4`) simultaneously.

3.  **➕ Stage 3: Accumulation**
    -   An 8-bit adder sums the results from the multiplication stage.

4.  **⬅️ Stage 4: Output**
    -   The final computed result is stored and made available for the next layer or written back to memory.

---

## 📊 Simulation and Results

The circuit's correctness was verified using a digital logic simulator. The pipeline demonstrated correct functionality across multiple test cases.

| Test Case | Inputs (`A`, `B`, `C`, `D`) | Calculation | Expected Result (Binary) | Status |
| :-------- | :-------------------------- | :--------------------------------------- | :----------------------- | :----- |
| **1** | `15`, `15`, `15`, `15`      | `(15×15) + (15×15) = 450`                | `111000010`              | ✅ Pass |
| **2** | `10`, `8`, `14`, `9`        | `(10×8) + (14×9) = 206`                  | `11001110`               | ✅ Pass |

### Performance Insights

Inspired by the **HyPipe** method in [1], this architecture targets ultra-high operational frequencies. The reference study showed that similar designs in 0.18μm technology could achieve speeds of **5 GHz**, roughly **3x faster** than conventional pipelining.

---

## 💡 Future Enhancements

To push the boundaries of performance even further, we propose the following upgrades:

### 1. Carry-Look-Ahead (CLA) Logic
-   **Problem:** Standard ripple-carry adders are slow because each bit must wait for the carry from the previous bit.
-   **Solution:** Replace them with **CLA adders**. CLA logic calculates all carry signals in parallel, dramatically reducing computational delay and enabling faster clock cycles.

### 2. Deskewing Registers
-   **Problem:** At gigahertz speeds, slight differences in signal arrival times (skew) can cause critical timing errors.
-   **Solution:** Implement **deskewing registers** at the inputs. These registers act as synchronizers, holding faster signals until slower ones catch up, ensuring all data enters the pipeline stages in perfect alignment.

---

## 📚 References

[1] Jos B. Sulistyo and Dong Sam Ha. "5 GHZ PIPELINED MULTIPLIER AND MAC IN 0.18μM COMPLEMENTARY STATIC CMOS". *International Symposium on Circuits and Systems*, 2003.

[2] Gopal Raut et al. "Designing a Performance-Centric MAC Unit with Pipelined Architecture for DNN Accelerators". *Circuits, Systems, and Signal Processing*, 2023.
