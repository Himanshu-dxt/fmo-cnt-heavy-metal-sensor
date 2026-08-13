\# FMO-CNT Heavy Metal Biosensor



\## Overview



This project computationally validates a room-temperature heavy metal biosensor based on the \*\*Fenna-Matthews-Olson (FMO) photosynthetic protein\*\* coupled to a \*\*Carbon Nanotube (CNT)\*\* field-effect transistor readout.



\*\*Key Result:\*\* Heavy metal binding to Site 7 causes a \*\*36.8% signal drop\*\*—well above the 5% detection threshold.



\---



\## How It Works



```

&#x20;   ┌─────────────────────────────────────────────────────────────────────┐

&#x20;   │                                                                     │

&#x20;   │   FMO PROTEIN                   +              CNT                  │

&#x20;   │   (7 Chlorophyll Sites)                      (Electrical Wire)      │

&#x20;   │                                                                     │

&#x20;   │   Light Energy Flows →──────────────────────→  Electrical Signal    │

&#x20;   │   (S1 → S2 → S3 → S4 → S5 → S6 → S7)                              │

&#x20;   │                                                                     │

&#x20;   │   Heavy Metals Bind to Site 7 → Energy Blocked → Signal Drops!     │

&#x20;   │                                                                     │

&#x20;   └─────────────────────────────────────────────────────────────────────┘

```



\---



\## Key Results



| Metric | Value |

| :--- | :--- |

| \*\*Clean CNT Signal\*\* | 8.67% |

| \*\*Metal CNT Signal\*\* | 5.48% |

| \*\*Signal Drop\*\* | \*\*36.8%\*\* |

| \*\*Best Binding Site\*\* | \*\*Site 7\*\* |

| \*\*Detection Threshold\*\* | 5% |

| \*\*Performance\*\* | \*\*7.4x above threshold\*\* |



\---



\## Results Summary



| FMO Site | Signal Drop at 100 cm⁻¹ Shift |

| :--- | :--- |

| Site 1 | 0.2% |

| Site 2 | 0.1% |

| Site 3 | 0.2% |

| Site 4 | 8.9% |

| Site 5 | 0.1% |

| Site 6 | 2.3% |

| \*\*Site 7\*\* | \*\*36.8% ✅\*\* |



\---



\## Figures



\### Figure 1: System Schematic



!\[System Schematic](plots/system\_schematic.png)



\### Figure 2: Validation Plot (Reproducing Ishizaki \& Fleming 2009)



!\[Validation Plot](plots/validation\_plot.png)



\### Figure 3: CNT Population Dynamics (All 8 Sites)



!\[CNT Population Dynamics](plots/cnt\_population\_dyn.png)



\### Figure 4: All Sites Comparison



!\[All Sites Comparison](plots/possible\_binding\_sites.png)



\### Figure 5: Clean vs Heavy Metal Performance



!\[Sensor Performance](plots/sensor\_performance\_summary.png)



\### Figure 6: Site 7 Response Curve



!\[Site 7 Response](plots/site7\_response.png)



\---



\## Requirements



```bash

pip install qutip numpy matplotlib scipy jupyter

```



\### Software Versions Tested



| Package | Version |

| :--- | :--- |

| QuTiP | ≥ 5.0.0 |

| NumPy | ≥ 1.24.0 |

| Matplotlib | ≥ 3.7.0 |

| Python | ≥ 3.9 |



\---



\## How to Run



\### Option 1: Run All Scripts



```bash

\# Clone the repository

git clone https://github.com/yourusername/fmo-cnt-heavy-metal-sensor.git

cd fmo-cnt-heavy-metal-sensor



\# Run the simulations

python scripts/cell1\_fmo\_dynamics.py

python scripts/cell2\_fmo\_cnt.py

python scripts/cell3\_heavy\_metal.py

python scripts/cell4\_all\_sites.py

```



\### Option 2: Run Jupyter Notebooks



```bash

jupyter notebook notebooks/fmo\_cnt\_simulation.ipynb

```



\### Option 3: Google Colab (No Installation)



1\. Open \[Google Colab](https://colab.research.google.com)

2\. Upload the `.ipynb` notebook

3\. Run all cells



\---



\## Folder Structure



```

fmo-cnt-heavy-metal-sensor/

│

├── plots/

│   ├── system\_schematic.png          # Figure 1

│   ├── validation\_plot.png           # Figure 2

│   ├── cnt\_population\_dyn.png        # Figure 3

│   ├── possible\_binding\_sites.png    # Figure 4

│   ├── sensor\_performance\_summary.png # Figure 5

│   └── site7\_response.png            # Figure 6

│

├── scripts/

│   ├── cell1\_fmo\_dynamics.py         # FMO validation

│   ├── cell2\_fmo\_cnt.py              # FMO + CNT

│   ├── cell3\_heavy\_metal.py          # Heavy metal simulation

│   └── cell4\_all\_sites.py            # All sites comparison

│

├── notebooks/

│   └── fmo\_cnt\_simulation.ipynb      # Complete Jupyter notebook

│

├── report/

│   └── report.tex                    # LaTeX report

│

├── README.md                         # This file

├── requirements.txt                  # Python dependencies

└── LICENSE                           # MIT License

```



\---



\## References



1\. \*\*Fenna, R. E., \& Matthews, B. W. (1975).\*\* Chlorophyll arrangement in a bacteriochlorophyll protein from \*Chlorobium limicola\*. \*Nature\*, 258(5536), 573-577.



2\. \*\*Adolphs, J., \& Renger, T. (2006).\*\* How proteins trigger excitation energy transfer in the FMO complex of green sulfur bacteria. \*Biophysical Journal\*, 91(8), 2778-2797.



3\. \*\*Ishizaki, A., \& Fleming, G. R. (2009).\*\* Theoretical examination of quantum coherence in a photosynthetic system at physiological temperature. \*Proceedings of the National Academy of Sciences\*, 106(41), 17255-17260.



4\. \*\*Muh, F., et al. (2007).\*\* α-helices direct excitation energy flow in the Fenna-Matthews-Olson protein. \*Proceedings of the National Academy of Sciences\*, 104(43), 16862-16867.



5\. \*\*Renger, T., et al. (2012).\*\* Normal mode analysis of the spectral density of the FMO light-harvesting protein. \*Journal of Physical Chemistry B\*, 116(50), 14565-14580.



6\. \*\*Engel, G. S., et al. (2007).\*\* Evidence for wavelike energy transfer through quantum coherence in photosynthetic systems. \*Nature\*, 446(7137), 782-786.



7\. \*\*Cao, J., et al. (2020).\*\* Quantum biology revisited. \*Science Advances\*, 6(14), eaaz4888.



8\. \*\*Lambert, N., et al. (2013).\*\* Quantum biology. \*Nature Physics\*, 9(1), 10-18.



9\. \*\*Khakurel, K. P., Fuertes, G., \& Zoldák, G. (2026).\*\* Quantum biology using ultrafast integrative and molecular engineering tools: A perspective. \*Computational and Structural Biotechnology Journal\*, 35(4), 0024.



10\. \*\*Aftab, S., et al. (2024).\*\* Nanomaterials-based field-effect transistor for protein sensing. \*ACS Sensors\*, 9(1), 9-22.



11\. \*\*Carbon Nanotube-Based Field-Effect Transistor Biosensors (2016-2025).\*\* \*Biosensors\*, 2025.



12\. \*\*Johansson, J. R., Nation, P. D., \& Nori, F. (2023).\*\* QuTiP: Quantum Toolbox in Python. https://qutip.org/



13\. \*\*World Health Organization (2021).\*\* Guidelines for Drinking-water Quality, 4th ed. https://www.who.int/publications/i/item/9789241549950



\---



\## License



MIT License



Copyright (c) 2026 Himanshu Kumar Dixit



Permission is hereby granted, free of charge, to any person obtaining a copy

of this software and associated documentation files (the "Software"), to deal

in the Software without restriction, including without limitation the rights

to use, copy, modify, merge, publish, distribute, sublicense, and/or sell

copies of the Software, and to permit persons to whom the Software is

furnished to do so, subject to the following conditions:



The above copyright notice and this permission notice shall be included in all

copies or substantial portions of the Software.



THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR

IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,

FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE

AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER

LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,

OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE

SOFTWARE.



\---



\## Author



\*\*Himanshu Kumar Dixit\*\*  

Government Engineering College, Ajmer  

Email: 24me19@ecajmer.ac.in  



\---



\## Acknowledgments



\- Scientist at the Department of Atomic Energy, Kolkata, for guidance on computational validation

\- QuTiP community for their open-source quantum simulation tools

\- Ishizaki \& Fleming (2009) for the FMO Hamiltonian parameters

