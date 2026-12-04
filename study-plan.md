# NCP-AIN study roadmap

Independent public roadmap based on the 33-topic study tracker, reviewed against the [official NCP-AIN objectives](https://www.nvidia.com/en-gb/learn/certification/ai-networking-professional/) on 2026-12-04. Personal dates and progress are maintained separately.

## Learning sequence

1. Complete NVIDIA InfiniBand Essentials (all units) first.
2. Establish a basic Ubuntu ibsim/OpenSM lab; complete Udemy InfiniBand Deep Dive, following the IB topics below. Study RDMA theory here, even though RXE practice is later.
3. Cover AI factory design and IB troubleshooting alongside the IB phase.
4. Complete NVIDIA Cumulus Linux Essentials; use PNETLab and DSX Air for Spectrum networking.
5. Complete NetQ Deployment and Installation, MLXLink and MLXCables, and SONiC Essentials at relevant points.
6. Complete Kubernetes, automation and integrated revision.

The introductory DSX Air course is optional for new users, not required for experienced users. NVIDIA InfiniBand Network Administration is officially recommended but paid; use the enrolled Udemy course and official documentation initially, then reassess gaps. Course-to-topic mappings are provisional where individual lectures have not been verified.

## Exam domains

| Domain | Weight |
|---|---:|
| InfiniBand networking | 30% |
| Spectrum networking | 30% |
| Troubleshooting | 20% |
| Automation and configuration | 10% |
| AI data center design and optimization | 5% |
| Kubernetes integration | 5% |

## Detailed topic and lab roadmap

The IDs below follow the source workbook; learning order is not necessarily numeric. All labs are proposed, not executed.

| ID | Training topic / resource | Practical exercise | Platform |
|---|---|---|---|
| IB-01 | NVIDIA InfiniBand Essentials first; Udemy architecture, addressing, link rates, flow control | Install ibsim, create basic topology, inspect GUIDs/LIDs and links | Ubuntu VM + ibsim |
| IB-02 | Udemy OpenSM; NVIDIA SM documentation | Start SM, discover fabric and examine forwarding | Ubuntu VM + ibsim |
| IB-03 | Udemy SM HA; MLNX-OS/NVOS documentation | Test standby SM if supported; separately rehearse switch provisioning, management access, config save, firmware upgrade and rollback | ibsim conditional; switch docs |
| IB-04 | Udemy PKeys; official partitioning docs | Configure full/limited membership and verify tables where supported | ibsim; no data-plane isolation test |
| IB-05 | Udemy SL/VL, QoS; NVIDIA QoS docs | Interpret QoS policy and SL/VL mapping | ibsim conditional; docs |
| IB-06 | Udemy routing, congestion and deadlocks; NVIDIA adaptive routing and self-healing docs | Compare routes before/after link fault; review hardware adaptive routing separately | ibsim + docs |
| IB-07 | Udemy UFM; NVIDIA UFM Enterprise docs | Interpret link state, bandwidth, topology and health; live UFM if accessible | Sample outputs / conditional UFM |
| DC-01 | AI factory architecture; NVIDIA Essentials courses and reference architecture | Draw compute, storage and management networks; distinguish storage options and fabric roles | Design exercise |
| DC-02 | Rail-optimized architecture, DGX SuperPOD; Udemy fabric design | Design two-rail fabric, calculate oversubscription and failure paths | Design; DSX Air Ethernet proxy |
| DC-03 | RDMA, GPUDirect RDMA/Storage, NCCL, NVLink; SHARP supplementary | Trace collective and memory paths; distinguish intra-node and inter-node | Design; GPU hardware unavailable |
| TR-01 | Udemy diagnostics; NVIDIA fabric utilities, IPoIB and drivers | Inject a link fault; try ibnetdiscover, ibnodes, iblinkinfo, ibdiagnet, ibping, ibstat where compatible | ibsim; support varies; docs fallback |
| TR-02 | NVIDIA MLXLink and MLXCables; optional CVT Fundamentals | Interpret link speed, width, BER and FEC; inspect cable diagnostics | Sample outputs; physical hardware needed for live values |
| SP-01 | NVIDIA Cumulus Linux Essentials; NVUE, L2, SVI, VRR | Configure interfaces, VLANs and routing | PNETLab Cumulus 5.12 / DSX Air |
| SP-02 | Cumulus Essentials FRR/BGP unnumbered; EVPN docs | BGP underlay, VXLAN EVPN, tenant VRFs, multihoming and route leaking | PNETLab / DSX Air |
| SP-03 | NVIDIA SONiC Essentials; Spectrum-X architecture | Compare NOSs; review/apply supported RoCE policy | DSX Air; SONiC availability conditional |
| SP-04 | Udemy RDMA fundamentals (study earlier); Linux RXE docs | Two Linux hosts; rdma link, ibv_devinfo, rping | Ubuntu VMs / PNETLab Linux guests; Soft-RoCE |
| SP-05 | Cumulus QoS and RoCE docs | Configure supported ECN/PFC and traffic classes; interpret hardware congestion behavior | DSX Air / PNETLab config; docs for ASIC behavior |
| SP-06 | DSX Air topology; WJH and telemetry docs | Inject forwarding faults; interpret WJH and telemetry samples | DSX Air / docs |
| SP-07 | NVIDIA NetQ Deployment and Installation; CloudAI Benchmark | Deploy NetQ if accessible; inspect route/interface and congestion samples | DSX Air conditional / docs |
| SP-08 | Getting Started with DOCA; install guide and profiles | Review supported OS and rehearse software install where supported | Disposable Ubuntu VM; no DPU |
| SP-09 | ConnectX SuperNIC manual; Spectrum-X congestion and adaptive routing | Interpret mlxconfig and driver output; plan verification | Docs / sample outputs |
| TR-03 | Cumulus resource diagnostics, WJH, NetQ | Interpret cl-resource-query and events; isolate forwarding faults | DSX Air / sample ASIC counters |
| TR-04 | perftest, NCCL and GPUDirect benchmarking | Run ib_write_bw and ib_write_lat over RXE if supported; interpret limits | Ubuntu VMs / PNETLab Linux guests |
| TR-05 | UFM System Health and System Dump | Diagnose sample alerts, link failures and root causes | Docs / conditional UFM |
| KU-01 | NVIDIA Network Operator deployment docs | Build small Kubernetes cluster; Helm, CRDs, supported deployment | Linux VMs / PNETLab guests |
| KU-02 | Network Operator verification docs | Inspect NicClusterPolicy, pod logs, resources, interfaces | Linux VMs; physical HCA/GPU validation unavailable |
| AU-01 | Cumulus Essentials; NVUE templates/configuration | Apply, export, diff, save and restore configuration | DSX Air / PNETLab |
| AU-02 | NVUE Ansible, ZTP; IB deployment automation concepts | VLAN and RoCE playbooks, idempotence, ZTP and HA verification | DSX Air / PNETLab; IB docs where required |
| RV-01 | IB revision, official sample questions | Repeat bring-up, partitioning and fault diagnosis | Ubuntu ibsim |
| RV-02 | Ethernet, Kubernetes and automation revision | Repeat EVPN, QoS, Ansible and operator verification | DSX Air / PNETLab / Linux |
| RV-03 | Original mock 1 | 120 min, 25 original questions and 4 timed tasks | Mixed |
| RV-04 | Original mock 2 | 120 min, 25 original questions and 4 fresh tasks | Mixed |
| RV-05 | Final review and readiness | Command sheets; light verification | Mixed |

## Constraints

- ibsim is a candidate management-plane simulator; native IB throughput, GPU RDMA, hardware adaptive routing and full command compatibility are not established.
- RXE is software RoCE, not native IB or hardware RDMA benchmarking.
- Virtual Ethernet NOSs are useful for configuration/control-plane practice, not physical ASIC behavior. NetQ/UFM/SONiC access is conditional.
- The official certification page reviewed on 2026-12-04 lists 20 questions, hands-on lab and 120 minutes. Mock format above is an independent training choice, not a claim about actual exam structure.
- Use comprehensive original notes, diagrams, calculations and actual lab evidence. Do not publish personal progress in technical notes or restricted course/exam content.

## References

- [Official exam objectives and sample questions](https://www.nvidia.com/en-gb/learn/certification/ai-networking-professional/)
- [NVIDIA Academy](https://www.nvidia.com/en-us/training/academy/self-paced-courses/)
- [Udemy InfiniBand Deep Dive](https://www.udemy.com/course/infiniband-deep-dive/)
- [ibsim](https://github.com/linux-rdma/ibsim)
- [RXE](https://github.com/linux-rdma/rdma-core/blob/master/Documentation/rxe.md)
- [DSX Air](https://docs.nvidia.com/switch-infrastructure/config-manager/getting-started/dsx-air-simulation-user-guide)
- [Publishing roadmap](10-posts/roadmap.md)
- [Practice roadmap](09-practice-exams/roadmap.md)
