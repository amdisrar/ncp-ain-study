# Unit 1 — Introduction to InfiniBand

**Course:** NVIDIA InfiniBand Essentials  
**Status:** Lesson completed on 2026-12-04; assessment pending.

## 1. What is InfiniBand?

InfiniBand (IB) is an open industry-standard interconnect architecture for compute nodes, storage and other infrastructure. It is independent of the host operating system: Linux, Windows and ESXi can use supported adapters and drivers.

The objective is not merely high link speed. The architecture is designed to improve network utilization, CPU efficiency and application performance together. Typical deployments include HPC, cloud infrastructure, machine learning, AI training and storage.

### Supplementary explanation: why AI needs a fast fabric

Distributed GPU training repeatedly exchanges data between compute nodes, for example during collective gradient synchronization. A slow or congested network can leave GPUs waiting. Bandwidth determines how much data can move per second; latency determines how long an individual operation takes. RDMA (Remote Direct Memory Access) allows suitably configured adapters to transfer data between registered memory regions with reduced CPU involvement and fewer software-path copies. InfiniBand supports RDMA natively; Ethernet can also support RDMA using RoCE. InfiniBand is not the only viable AI networking technology. We will study RDMA and collectives separately in later units.

## 2. InfiniBand bandwidth and generations

A link is characterized by its data rate and width (number of physical lanes).

**Nominal link bandwidth = nominal lane rate × number of lanes.**

| Generation | Full name | Approximate nominal rate per lane | Common 4X nominal link rate |
|---|---|---:|---:|
| SDR | Single Data Rate | 2.5 Gbps | 10 Gbps |
| DDR | Double Data Rate | 5 Gbps | 20 Gbps |
| QDR | Quadruple Data Rate | 10 Gbps | 40 Gbps |
| FDR | Fourteen Data Rate | 14 Gbps | 56 Gbps |
| EDR | Enhanced Data Rate | 25 Gbps | 100 Gbps |
| HDR | High Data Rate | 50 Gbps | 200 Gbps |
| NDR | Next Data Rate | 100 Gbps | 400 Gbps |
| XDR | Extended Data Rate | 200 Gbps | 800 Gbps |

**Course notes and corrections:** Page 5 of the introductory material labels the single-rate 10 Gbps entry DDR, which is a typo; it should be SDR. DDR and XDR have been added for context; the slide itself ends at NDR. Nominal rates in the table are generation labels, not uniformly raw signaling rates or measured payload rates.

### 2.1 Why is FDR called Fourteen Data Rate?

SDR, DDR and QDR refer to multiples of the original 2.5 Gbps signaling rate. FDR changes the naming convention: it refers to approximately 14 Gbps per lane, not fourteen times SDR.

For a 4X FDR link:

- Approximate nominal bandwidth: 14 × 4 = 56 Gbps.
- Actual signaling rate per lane: 14.0625 Gbps.
- Raw aggregate line rate: 14.0625 × 4 = 56.25 Gbps.
- FDR uses 64b/66b encoding: 64 data bits per 66 transmitted bits.
- Encoding efficiency: 64 / 66 = 96.97%.
- Rate after encoding: 56.25 × 64 / 66 ≈ 54.55 Gbps.
- In bytes: 54.545... / 8 ≈ 6.82 GB/s (decimal).

This is before additional link, transport and application overhead. It is not a promise of actual application throughput.

### 2.2 Why does encoding matter?

Physical links transmit encoded data, not merely application bytes. SDR, DDR and QDR use 8b/10b encoding, so their coding efficiency is 80%. FDR uses more efficient 64b/66b encoding.

| Generation | Raw rate for four lanes | Encoding | Rate after encoding |
|---|---:|---|---:|
| SDR | 10 Gbps | 8b/10b | 8 Gbps |
| DDR | 20 Gbps | 8b/10b | 16 Gbps |
| QDR | 40 Gbps | 8b/10b | 32 Gbps |
| FDR10 | 41.25 Gbps | 64b/66b | 40 Gbps |
| FDR | 56.25 Gbps | 64b/66b | 54.55 Gbps |
| EDR | 103.125 Gbps | 64b/66b | 100 Gbps |

FDR10 is a useful supplementary example: it provides 40 Gbps after encoding compared with QDR's 32 Gbps, despite similar raw signaling rates. Modern generations also use other physical-layer techniques and may have FEC overhead; do not assume one formula for every generation.

### 2.3 What is a physical lane?

A lane is a high-speed communication channel. Multiple lanes can operate in parallel to form a single logical port-to-port link. Each bidirectional lane has transmit and receive paths.

```text
                 One 4X FDR link
Port A                                         Port B
       TX lane 1 ────────────────────────────>
       RX lane 1 <────────────────────────────
       TX lane 2 ────────────────────────────>
       RX lane 2 <────────────────────────────
       TX lane 3 ────────────────────────────>
       RX lane 3 <────────────────────────────
       TX lane 4 ────────────────────────────>
       RX lane 4 <────────────────────────────

       Nominal 56 Gbps in each direction
```

The link is full duplex. A nominal 56 Gbps FDR link can transmit and receive simultaneously at its respective directional rates. Adding the two directions gives 112 Gbps nominal aggregate bidirectional capacity; it does not turn a one-way transfer into a 112 Gbps transfer.

### 2.4 Is four the maximum number of lanes?

No. InfiniBand specifications have included different widths, including 1X, 2X, 4X, 8X and 12X. Availability varies with generation and device. Four lanes are common, not a universal maximum.

| Width | Lanes | Illustrative rate at 14 Gbps/lane |
|---|---:|---:|
| 1X | 1 | 14 Gbps |
| 2X | 2 | 28 Gbps |
| 4X | 4 | 56 Gbps |
| 8X | 8 | 112 Gbps |
| 12X | 12 | 168 Gbps |

These are arithmetic examples, not a compatibility matrix for FDR hardware. Adding lanes consumes more connector, board and cable resources; increasing per-lane rate can instead increase bandwidth at similar lane counts. Higher rates bring signal integrity, power and reach challenges.

## 3. Supplementary discussion: QSFP, physical cables and Ethernet

### 3.1 A familiar data center example

A 40GbE QSFP+ connection between a compute node and storage network uses four nominal 10 Gbps lanes. QSFP means Quad Small Form-factor Pluggable. The operating system normally sees a single 40GbE interface, not four separate 10GbE interfaces. The four lanes are combined by the physical-layer implementation. Actual application throughput is lower than the nominal interface rate.

```text
Compute node      Single 40G QSFP+ assembly       Storage switch
[ QSFP+ ] ===== lane 1: 10G ==================== [ QSFP+ ]
          ===== lane 2: 10G ====================
          ===== lane 3: 10G ====================
          ===== lane 4: 10G ====================
               One logical 40GbE interface
```

One direction is shown. Full duplex allows 40 Gbps transmit and 40 Gbps receive simultaneously (80 Gbps aggregate, not 80 Gbps in one direction).

### 3.2 Are lanes actual cables or logical channels?

The answer depends on the medium. A lane is a physical-layer channel, not an independent network interface. It may use separate conductors or fibers, or a separate optical wavelength on a shared fiber.

**DAC (Direct Attach Copper):** a typical passive four-lane QSFP+ DAC assembly contains eight high-speed differential pairs. A differential pair consists of two conductors carrying complementary signals; the receiver measures their voltage difference. Each bidirectional lane uses one TX pair and one RX pair, so four lanes use 4 × 2 × 2 = 16 high-speed signal conductors, excluding shielding, grounds and other conductors. All fit inside one outer jacket.

```text
One outer jacket
+---------------------------------------------+
| Lane 1: TX pair (+,-) | RX pair (+,-)        |
| Lane 2: TX pair (+,-) | RX pair (+,-)        |
| Lane 3: TX pair (+,-) | RX pair (+,-)        |
| Lane 4: TX pair (+,-) | RX pair (+,-)        |
+---------------------------------------------+
```

**Parallel optics (40GBASE-SR4):** four separate transmit fibers and four receive fibers carry the four channels in opposite directions. An MPO-12 connector may be used with eight active fibers. This does not mean twelve active lanes.

**Wavelength multiplexing (40GBASE-LR4):** four optical wavelengths carry four nominal 10 Gbps channels over one transmit fiber. A second fiber carries the reverse direction. A multiplexer combines wavelengths and a demultiplexer separates them. Thus four channels do not always require four distinct fibers.

```text
Parallel optics:  TX1 ==== fiber 1 ==== RX1
                  TX2 ==== fiber 2 ==== RX2
                  TX3 ==== fiber 3 ==== RX3
                  TX4 ==== fiber 4 ==== RX4

WDM optics:       λ1 ─┐                   ┌─ λ1
                  λ2 ─┼─ MUX == fiber == DEMUX ─ λ2
                  λ3 ─┤                   ├─ λ3
                  λ4 ─┘                   └─ λ4
```

Both diagrams show one direction only. An AOC (Active Optical Cable) integrates optical electronics and fiber in a fixed cable assembly; a DAC uses copper. Detachable optical modules and fiber patch cables are another option.

| 40GbE implementation | Channels per direction | Physical paths for full duplex |
|---|---|---|
| QSFP+ DAC | 4 electrical | 8 differential pairs |
| SR4 parallel optics | 4 optical | 8 active fibers |
| LR4 wavelength multiplexing | 4 optical wavelengths | 2 fibers |

The actual cable type in any existing data center must be established from the part number, transceiver type or inspection; QSFP+ alone does not establish which medium is used.

### 3.3 Ethernet transceiver examples

| Form factor / example | Typical nominal lane configuration | Interface rate |
|---|---|---:|
| SFP+ | 1 × 10G | 10G |
| SFP28 | 1 × 25G | 25G |
| QSFP+ | 4 × 10G | 40G |
| QSFP28 | 4 × 25G | 100G |
| QSFP56 | 4 × 50G | 200G |
| QSFP112 | 4 × 100G | 400G |
| OSFP (example) | 8 × 100G | 800G |

These are representative configurations, not universal rules. A form factor describes the connector/module family; it is not an entire network protocol or fixed optical implementation. For example, a modern 100GbE implementation may also use two 50G lanes or one 100G lane. XDR InfiniBand can use four 200G lanes for an 800G link. Do not equate every OSFP module with one logical 800G port.

### 3.4 Breakout cables

A supported 100G QSFP28 port can be configured to break out into four separate 25G SFP28 interfaces using compatible hardware and software.

```text
                       +--- SFP28 25G port 1
QSFP28 100G port ------+--- SFP28 25G port 2
                       +--- SFP28 25G port 3
                       +--- SFP28 25G port 4
```

Unlike a normal 100G link, breakout mode creates separate logical network interfaces. Both ends, cables, port capabilities and switch configuration must support the selected breakout mode.

### 3.5 Physical lane aggregation versus LACP

| Property | Single 40G QSFP+ link | Four 10G interfaces with LACP |
|---|---|---|
| Physical link assemblies | 1 | 4 in the typical example |
| Logical/member interfaces | 1 port | 4 member ports plus aggregate |
| Combining mechanism | Physical-layer lane distribution | Data-link aggregation |
| Nominal aggregate per direction | 40 Gbps | 40 Gbps |
| Typical capacity of one flow | Up to 40G | Up to 10G with per-flow hashing |

A single 40G link can distribute its encoded data across physical lanes; the upper layers do not select separate lane interfaces. LACP coordinates member links; forwarding commonly hashes flows onto individual members to avoid packet reordering. The per-flow limitation depends on the load-distribution implementation, and actual throughput is subject to overhead and endpoint limitations. These are different mechanisms despite similar aggregate bandwidth.

## 4. InfiniBand architecture layers

The course identifies five architectural layers. The explanations below are supplementary context, not a verbatim course transcript.

| Layer | Main responsibility |
|---|---|
| Upper layer | Application-facing protocols and communication interfaces |
| Transport | End-to-end transport services, including reliability depending on transport type |
| Network | Global addressing and forwarding across IB subnets |
| Link | Local subnet packet forwarding, local addressing and link-level flow control |
| Physical | Electrical/optical signaling, lane width, link training and physical media |

The model is useful for troubleshooting. Start with physical connectivity and negotiated speed/width before investigating local fabric forwarding, addressing or application transport. The comparison with OSI is approximate, not a one-to-one mapping.

## 5. Fabric components and network topology

| Component | Role | Familiar Ethernet analogy (approximate) |
|---|---|---|
| Host / server | Compute or storage endpoint | Server |
| HCA (Host Channel Adapter) | Connects the host to IB; implements transport and RDMA-related functions | NIC / RDMA-capable NIC |
| IB switch | Forwards packets within a subnet | Ethernet switch |
| SM (Subnet Manager) | Discovers and configures the fabric, assigns LIDs and programs forwarding | Centralized fabric controller |
| IB router | Connects different InfiniBand subnets | Router |
| IB-to-Ethernet gateway | Enables IP traffic exchange between IB and Ethernet networks | Protocol gateway |

### 5.1 Subnet Manager

A native InfiniBand subnet requires an active Subnet Manager to initialize and manage its fabric. It discovers the topology, assigns local identifiers (LIDs), calculates paths and configures forwarding tables. Multiple SM instances may provide redundancy: one master actively manages the subnet and standby instances can take over according to election rules. SM is a management/control-plane role, not an inline forwarding appliance. It may run on a switch or host, depending on implementation.

### 5.2 Leaf-spine example

```mermaid
flowchart TD
  S1[IB Spine 1] --- L1[IB Leaf 1]
  S1 --- L2[IB Leaf 2]
  S2[IB Spine 2] --- L1
  S2 --- L2
  L1 --- H1[Host 1 / HCA]
  L1 --- H2[Host 2 / HCA]
  L2 --- H3[Host 3 / HCA]
  L2 --- H4[Host 4 / HCA]
  SM[Master SM] -. Management role .- S1
  SB[Standby SM] -. Management role .- S2
```

Original conceptual diagram, not a reproduction of the course image. SM placement is illustrative. The redundant uplinks provide multiple possible paths. Fat-tree designs are commonly used for high-bandwidth fabrics; actual routing, blocking ratio and resilience depend on the topology and configuration.

### 5.3 Router versus gateway

An IB router connects IB subnets; an IB-to-Ethernet gateway connects IP communication across different link technologies. An ordinary Ethernet switch cannot directly forward native IB packets simply because both use QSFP cables.

## 6. NVIDIA Mellanox product portfolio

Historical examples discussed in Unit 1:

| Product | Category | Course example |
|---|---|---|
| Quantum QM8700 | Edge switch | 40 HDR 200 Gbps ports in 1U |
| Quantum CS8500 | Director switch | 800 HDR 200 Gbps ports; integrated fat-tree |
| ConnectX-6 VPI | Host adapter | Up to 200 Gbps per port |
| Mellanox Skyway | IB-to-Ethernet gateway | EDR/HDR to 100/200G Ethernet |
| LinkX AOC | Active optical cable | HDR 200G QSFP56 |
| LinkX DAC | Direct attach copper | HDR 200G QSFP56 |

A director integrates a large switching fabric into one chassis; an edge switch connects endpoints or other switches. VPI (Virtual Protocol Interconnect) supports selectable network protocols on appropriate adapter models/configurations. Verify supported modes rather than assuming simultaneous IB and Ethernet on every port. These product examples reflect the course era, not a complete current NVIDIA catalog.

## 7. Customer segments

- HPC: distributed numerical and scientific workloads.
- AI/ML: GPU clusters exchanging model and training data.
- Data centers and cloud: scalable compute and storage communication.
- Storage: fast access to remote data where supported by the storage protocol.

The course shows examples of HDR-based supercomputers as illustrations of adoption. Performance figures are system-level historical examples, not universal IB benchmarks. FLOPS measure floating-point compute performance, not link bandwidth.

## 8. Original knowledge assessment

1. Explain the difference between an HCA, IB switch and SM.
2. Why would a subnet use a standby SM?
3. Distinguish an IB router from an IB-to-Ethernet gateway.
4. Calculate nominal bandwidth for four 50 Gbps lanes.
5. Why is FDR named Fourteen Data Rate, rather than fourteen times SDR?
6. Calculate raw and post-encoding bandwidth for 4X FDR.
7. Why does QDR's raw 40 Gbps correspond to 32 Gbps after encoding?
8. How many signal conductors are used for four bidirectional DAC lanes?
9. Compare SR4 and LR4 fiber counts and channel separation.
10. Explain why a single 40G QSFP+ link differs from four 10G LACP links.
11. What happens when a supported 100G port is configured for 4 × 25G breakout?
12. Identify Quantum, ConnectX, Skyway and LinkX product roles.

### Answer key

1. HCA connects a host; switch forwards packets; SM configures the subnet.
2. Management-plane redundancy.
3. IB router connects IB subnets; gateway enables IP exchange with Ethernet.
4. 200 Gbps nominal.
5. Approximately 14 Gbps per lane.
6. 56.25 Gbps raw; approximately 54.55 Gbps after 64b/66b encoding.
7. 8b/10b encoding has 80% efficiency.
8. 16 high-speed signal conductors (eight differential pairs).
9. SR4 uses eight active fibers for bidirectional four-lane communication; LR4 uses four wavelengths per direction over a duplex fiber pair.
10. Physical-layer distribution versus aggregation of independent member interfaces.
11. Four independent logical interfaces are available if supported/configured.
12. Switches, host adapters, gateways and cables/interconnects respectively.

## 9. Practical relevance and lab status

No lab executed for this introductory unit. Later labs can investigate negotiated link speed and width, discovery, LIDs, subnet manager behavior and port counters. Native InfiniBand fabric behavior requires a suitable environment; ibsim is a candidate for management-plane experiments, not a validated hardware performance simulator. PNETLab and DSX Air are planned for supported Ethernet labs.

## 10. References and scope

Primary course source: NVIDIA InfiniBand Essentials, Unit 1 — Introduction to InfiniBand (pages 4–8, 10–15 and 17–19). Course material is not redistributed. Additional explanations, diagrams, calculations, Ethernet comparisons and original questions were developed during study.

- [NVIDIA InfiniBand interface commands](https://docs.nvidia.com/networking/display/NVIDIANVOSUserManualforInfiniBandSwitchesv25025002/InfiniBand-Interface-Commands)
- [NVIDIA FDR switch manual](https://network.nvidia.com/related-docs/user_manuals/SX6506_User_Manual.pdf)
- [NVIDIA InfiniBand DAC cables](https://www.nvidia.com/en-eu/networking/infiniband/direct-attach-copper-cables/)
- [NVIDIA Ethernet optical transceivers](https://www.nvidia.com/en-eu/networking/ethernet/optical-transceivers/)
- [NVIDIA Cumulus Linux Layer 1 troubleshooting](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-57/Monitoring-and-Troubleshooting/Troubleshoot-Layer-1/)
- [NVIDIA Layer 1 data center cheat sheet](https://docs.nvidia.com/networking-ethernet-software/knowledge-base/Setup-and-Getting-Started/layer-1-Data-Center-Cheat-Sheet/)
- [NVIDIA networking interconnect documentation](https://networking-docs.nvidia.com/interconnect)

Independent learning notes; not official exam questions or an exhaustive exam blueprint.
