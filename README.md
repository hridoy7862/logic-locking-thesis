Enhancing Hardware Security With Advancements in Logic Locking Techniques
Undergraduate thesis | Department of Electrical and Electronic Engineering  
Rajshahi University of Engineering & Technology (RUET), Bangladesh  
Author: Md Reajul Karim Hridoy  
Supervisor: Dr. S. M. Abdur Razzak
Overview
Logic locking protects a hardware design by inserting additional key-controlled gates into the original circuit. The circuit is intended to operate as designed only when the correct secret key is applied. This can help protect hardware intellectual property in an outsourced or untrusted integrated-circuit (IC) supply chain.
The thesis studies logic locking from two perspectives:
Attack: how an adversary with access to a locked netlist and a functional IC may identify key values and recover the original functionality.
Defense: how key-gate placement can be selected to increase the number of non-mutable key-gates and strengthen the locked design.
What is logic locking?
The example below shows a circuit locked with two key-gates, `K1` and `K2`. The functional inputs are `I1–I6`; `K1` and `K2` are additional key inputs connected to the inserted key-gates.
![Example of a logic-locked circuit with two key-gates](assets/logic-locking-circuit.png)
Logic locking changes a circuit's behavior when an incorrect key is applied. The intended key restores the original circuit functionality.
1. Attack algorithm
The attack algorithm takes a locked netlist, access to a functional IC, and the key inputs. Its objective is to identify a valid key and update the netlist toward the original functionality.
The algorithm handles different key-gate structures in stages:
Runs of key-gates: identify consecutive key-gates and replace a run with an equivalent XOR-gate representation to reduce the key-search problem.
Isolated key-gates: compute and apply a sensitization pattern that propagates the effect of an individual key-bit to an observable output.
Convergent key-gates: for concurrently or sequentially mutable keys, search for a golden pattern that mutes one key's effect while sensitizing another. If no suitable golden pattern is available, use brute-force search for that group.
Non-mutable key-gates: use brute-force search for the remaining non-mutable key-gates.
Candidate validation: generate input patterns, simulate each candidate key on the updated netlist, apply the same patterns to the functional IC, and compare the simulated and observed outputs. A matching candidate is treated as a valid key.
The presentation's attack pseudocode is shown below.
![Attack algorithm for logic locking](assets/attack-algorithm.png)
2. Defensive algorithm: judicious key-gate insertion
The defense algorithm aims to insert key-gates at locations that are pairwise secure with previously selected key-gates. The presentation identifies a limitation in the earlier strong logic-locking approach: the first key-gate was selected randomly, and the search could have high computational cost.
The proposed judicious initialization addresses the first-key selection by ranking candidate gates according to the number of other gates they converge with. The algorithm then:
Builds a ranked list of candidate gate locations using their convergence counts.
Selects a high-ranked candidate for initialization.
Evaluates candidate locations for pairwise security with the already selected key-gates, using the stated theorem and ATPG checks.
Inserts a key-gate when the required pairwise-security condition is met and updates the current clique and key-gate set.
If no suitable candidate remains, initializes another group using the highest-ranked unprocessed candidate.
The objective is to construct a larger set (clique) of pairwise-secure key-gates, increasing the number of non-mutable key-gates.
![Judicious key-gate insertion algorithm](assets/judicious-key-gate-insertion.png)
Experimental results
The presentation evaluates the methods using ISCAS-85 benchmark circuits and compares four approaches:
RI — Random Insertion
FI — Fault Impact-based Insertion
SLRI — Strong Logic Locking with Random Initialization
SLJI — Strong Logic Locking with Judicious Initialization
Key-gate security results
The reported largest clique sizes were:
Technique	Largest clique size
RI	38
FI	50
SLRI	70
SLJI	128
The presentation reports that SLJI produced 15× more non-mutable key-gates than the random-initialization approach. It also reports that SLJI achieved the largest clique (128), compared with 70 for SLRI.
![Key-gate type distribution and largest clique-size comparison](assets/key-gate-results.png)
Area, power, and delay overhead
The presentation also compares implementation overhead qualitatively:
Technique	Area overhead	Power overhead	Delay overhead
RI	High	Highest	Low
FI	Medium	Medium	Medium
SLRI	Low	Medium	High
SLJI	Low	High	Highest
These are the qualitative categories shown in the thesis presentation; the benchmark plots are included below for context. The results illustrate the trade-off between stronger key-gate security and implementation cost. The presentation also describes SLJI+TI as retaining the same secure gates while improving runtime.
![Area, power, and delay overhead comparisons](assets/ppa-overhead.png)
Conclusion
The thesis proposes a logic-locking approach based on pairwise-secure key-gate insertion and a judicious initialization strategy. In the reported ISCAS-85 experiments, this approach increased the size of the largest clique and the number of non-mutable key-gates. The evaluation also considered area, power, delay, and attack execution time, highlighting that security improvements must be assessed alongside implementation overhead.
Thesis presentation
The full 24-slide presentation is available here:
View the thesis presentation (PDF)
---
This repository presents the work described in the undergraduate thesis presentation. The figures and reported results are reproduced from that presentation.
