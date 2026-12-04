# Unit 1 — Introduction to InfiniBand

Course: NVIDIA InfiniBand Essentials. Unit completed on 2026-12-04; review pending.

## Core takeaways

InfiniBand is an open interconnect architecture for compute, storage and other systems, independent of the host OS. It targets efficient communication and application performance. Typical applications include AI, machine learning, HPC and cloud infrastructure.

## Link speeds

| Generation | Nominal four-lane speed |
|---|---:|
| SDR | 10 Gbps |
| DDR | 20 Gbps |
| QDR | 40 Gbps |
| FDR | 56 Gbps (approximate) |
| EDR | 100 Gbps |
| HDR | 200 Gbps |
| NDR | 400 Gbps |
| XDR | 800 Gbps |

The introductory slide mislabels SDR as DDR and ends at NDR. DDR and XDR are supplemental corrections. Early line rates differ from usable bandwidth because of encoding overhead: SDR, DDR and QDR provide 8, 16 and 32 Gbps respectively before higher-layer overhead. See [NVIDIA cabling overview](https://docs.nvidia.com/dgx-superpod/design-guide-cabling-data-centers/latest/infiniband-overview.html) and [NVIDIA InfiniBand FAQ](https://network.nvidia.com/files/pdf/whitepapers/InfiniBandFAQ_FQ_100.pdf).

## Architecture

Five layers: physical, link, network, transport and upper layer. The fabric combines host adapters, switches and a subnet manager; routers connect IB subnets and gateways enable IP exchange with Ethernet networks. A standby subnet manager can provide redundancy for the active master.

## Product categories

The lesson illustrates Quantum switches (QM8700 edge and CS8500 director), ConnectX-6 VPI adapters, Skyway gateways and LinkX optical/copper cables. These are historical examples, not a current product inventory. CS8500 illustrates a chassis-integrated fat-tree. Focus on component roles.

## Original review questions

1. Which component connects a compute host to the InfiniBand fabric?
2. Which component manages an InfiniBand subnet, and why deploy a standby?
3. What is the difference between an InfiniBand router and an InfiniBand-to-Ethernet gateway?
4. What nominal bandwidth does a four-lane link provide at 50 Gbps per lane?
5. Why is a nominal 40 Gbps QDR link not equivalent to 40 Gbps usable payload throughput?

## Lab status

No lab performed for this introductory unit. Fabric discovery and management experiments are planned for later units.

Source: NVIDIA InfiniBand Essentials, Unit 1 (Introduction to InfiniBand). Independently authored notes; no training slides or original assessment material reproduced.
