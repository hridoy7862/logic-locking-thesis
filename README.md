
# Enhancing Hardware Security With Advancements in Logic Locking Techniques

**Undergraduate Thesis | Electrical and Electronic Engineering**  
**Rajshahi University of Engineering & Technology (RUET), Bangladesh**

**Author:** Md Reajul Karim Hridoy  
**Supervisor:** Dr. S. M. Abdur Razzak

---

## 1. Overview
<img width="771" height="257" alt="image" src="https://github.com/user-attachments/assets/23649862-dd00-4ee0-af3f-ad776f08b788" />

The globalization of the semiconductor supply chain has increased the risk of hardware IP theft, unauthorized IC fabrication, and reverse engineering. Logic locking is a hardware security technique that protects a digital circuit by inserting additional key-controlled gates into its original design. The circuit operates correctly only when the correct secret key is applied.

This thesis investigates logic locking from both the attacker's and the defender's perspectives. The work focuses on analyzing key-gate vulnerabilities, developing an attack algorithm to identify valid keys, and designing an improved key-gate insertion strategy to strengthen circuit protection.


## 2. What Is Logic Locking?

Logic locking protects a digital design by inserting additional key gates into the original circuit. These gates are controlled by secret key inputs. When the correct key is applied, the circuit produces its intended functionality. An incorrect key changes the circuit's behavior.

The objective is to make unauthorized recovery of the original circuit functionality difficult while keeping the implementation overhead manageable.

<img width="447" height="307" alt="image" src="https://github.com/user-attachments/assets/dd6c14ac-7da0-485b-92b1-ebb4f9150ba5" />


## 3. Research Objectives

- Investigate the effectiveness and vulnerabilities of logic locking techniques.
- Analyze the impact of key-gate insertion strategies on hardware security.
- Develop an algorithm for analyzing attacks against locked circuits.
- Propose an improved key-gate insertion algorithm.
- Evaluate the trade-offs between security and implementation overhead.

## 4. Attack on Logic Locking

The attack methodology investigates how an attacker with access to a locked netlist and a functional IC can identify valid key values.

### Key-Gate Classification

The analysis considers four important key-gate structures:

- **Runs of key-gates:** Multiple key-gates connected in a sequence. They may be replaced by a single equivalent key-gate to reduce the search space.
- **Isolated key-gates:** Key-gates that can be individually sensitized to an output using suitable input patterns.
- **Dominating key-gates:** Key-gates that lie on every path between another key-gate and the circuit outputs.
- **Convergent key-gates:** Key-gates whose effects interact, including concurrently mutable, sequentially mutable, and non-mutable key-gates.

### Algorithm 1: Attack on Logic Locking

The proposed attack algorithm follows these steps:

1. Identify runs of key-gates and replace them with equivalent XOR gates.
2. Analyze the remaining isolated key-gates using sensitization patterns.
3. Identify golden patterns that can determine concurrently mutable key-bits.
4. Use brute-force search for key-gates that cannot be individually resolved through sensitization.
5. Compare simulated outputs with the outputs of the functional IC to identify valid key combinations.
6. Update the locked netlist as key values are determined.

The algorithm combines structural analysis, input-pattern sensitization, and brute-force search to investigate key recovery.

<img width="977" height="607" alt="image" src="https://github.com/user-attachments/assets/0c8d9da9-6eda-4c32-8aea-a681abc9b653" />

## 5. Defensive Approach: Strong Logic Locking

The defensive approach focuses on inserting key-gates at locations that improve resistance to attacks.

A key-gate interference graph is constructed to analyze the relationships between key-gates. In this graph:

- Nodes represent key-gates.
- Edges represent relationships between key-gates.
- Solid edges represent non-mutable relationships.
- Dotted edges represent mutable relationships.

The objective is to identify insertion locations that produce pairwise-secure key-gates and increase the number of non-mutable key-gates.

### Algorithm 2: Judicious Key-Gate Insertion

The original strong logic locking approach used random initialization for the first key-gate. This research addressed that limitation through a judicious selection strategy.

The proposed algorithm works as follows:

1. Analyze the circuit and calculate the number of gates each candidate gate converges with.
2. Rank candidate locations based on their convergence count.
3. Select a high-ranking location for the initial key-gate.
4. Construct and update the key-gate interference graph.
5. Identify candidate locations that satisfy pairwise security conditions.
6. Insert new key-gates while maintaining non-mutable relationships with previously inserted key-gates.
7. Update the key-gate structure until the required key size is reached or no suitable candidate remains.

This strategy aims to increase the number of non-mutable key-gates while improving the security of the locked circuit.

<img width="1125" height="637" alt="image" src="https://github.com/user-attachments/assets/f97e8499-e9f7-49dd-a4b5-e26c80372708" />


## 6. Experimental Results

The proposed techniques were evaluated using ISCAS-85 benchmark circuits. Four logic locking approaches were compared:

| Technique | Description | Largest Clique Size |
|---|---|---:|
| RI | Random Insertion | 38 |
| FI | Fault Impact-based Insertion | 50 |
| SLRI | Strong Logic Locking with Random Initialization | 70 |
| SLJI | Strong Logic Locking with Judicious Initialization | 128 |

### Key Findings

- **RI:** Produced fewer non-mutable key-gates and comparatively weaker security.
- **FI:** Approximately 80% of inserted key-gates were runs or isolated key-gates.
- **SLRI:** Achieved a largest clique size of 70 using random initialization.
- **SLJI:** Achieved a largest clique size of 128 and produced 15 times more non-mutable key-gates than random initialization.

The results demonstrate the benefit of judicious initial key-gate selection and pairwise-secure insertion.

<img width="547" height="372" alt="image" src="https://github.com/user-attachments/assets/1e879293-597b-4ae8-8bad-8b7ecbc805ab" />


## 7. Area, Power, and Delay Analysis

The implementation overhead of different logic locking techniques was also evaluated.

The reported comparisons showed:

- **Area:** RI had high overhead, while SLRI and SLJI had low overhead.
- **Power:** RI had the highest overhead; FI and SLRI had medium overhead, while SLJI had high overhead.
- **Delay:** RI had low overhead, FI had medium overhead, SLRI had high overhead, and SLJI had the highest overhead.

These results highlight the trade-off between stronger key-gate protection and physical implementation cost.

<img width="1262" height="672" alt="image" src="https://github.com/user-attachments/assets/479e578f-3b9f-4b2f-be94-f6e979ef66a3" />


## 8. Conclusion

This thesis investigated logic locking from both attack and defense perspectives. An attack algorithm was developed to analyze key-gate structures and recover valid key values using sensitization patterns, golden patterns, and brute-force search.

On the defensive side, a judicious key-gate insertion strategy was proposed to improve the number of non-mutable key-gates. Experimental results on ISCAS-85 benchmark circuits demonstrated a larger clique size and a reported 15-fold improvement in non-mutable key-gate insertion compared with random initialization.

The work highlights the importance of considering both structural security and implementation overhead when designing logic locking techniques.

## 9. Future Research Directions

Potential directions identified in the thesis include:

- Reducing area, power, and delay overhead.
- Extending the approach to sequential logic locking.
- Exploring machine learning techniques for logic locking.
- Investigating formal security proofs.

## 10. Thesis Presentation

The complete undergraduate thesis presentation is available below:

[**View Thesis Presentation (PDF)**](./Thesis_Presentation_Logic_Locking.pdf)

---

## Research Areas

Hardware Security | Logic Locking | Hardware IP Protection | Digital Circuit Design | IC Security
