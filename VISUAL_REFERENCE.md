# Visual Architecture & Call Flow Reference

## Call Flow Diagram

### AM64x: Initialization Sequence
```
main()
  │
  ├─→ HWAL_init()
  │     └─→ Initialize hardware abstraction layer
  │
  ├─→ DEVICE_PROFILE_INTF_init()
  │     └─→ Load device profile (Generic or Discrete I/O)
  │
  ├─→ EI_APP_TASK_init()
  │     ├─→ EI_API_ADP_new(1)
  │     │     └─→ Create adapter instance
  │     │
  │     ├─→ DEVICE_PROFILE_CFG_init()
  │     │     └─→ Load configuration
  │     │
  │     ├─→ EI_APP_TASK_stackInit()  ◄─── HARDWARE SPECIFIC
  │     │     ├─→ Get PRU config (DRV_PRUICSS_getCfgParams())
  │     │     ├─→ Get MAC address (DRV_BOARD_getMac())
  │     │     ├─→ Load PRU firmware pointers
  │     │     ├─→ EI_API_ADP_pruicssInit(&tParam)  ◄─── MUST REPLACE
  │     │     │     └─→ Initialize PRU-ICSS block
  │     │     │     └─→ Load firmware into PRU0 & PRU1
  │     │     │     └─→ Configure PHY
  │     │     └─→ EI_API_ADP_pruicssStart()  ◄─── MUST REPLACE
  │     │           └─→ Start PRU processors
  │     │
  │     ├─→ EI_API_CIP_NODE_new()  ◄─── PORTABLE
  │     │     └─→ Create CIP node
  │     │
  │     ├─→ DEVICE_PROFILE_INTF_taskInit()  ◄─── PORTABLE
  │     │     └─→ Initialize profile CIP objects
  │     │
  │     └─→ EI_API_ADP_init(adapter, params)  ◄─── PORTABLE
  │           └─→ Configure adapter parameters
  │
  └─→ EI_APP_TASK_main() (Main loop in thread)
        └─→ while(1) {
              ├─→ EI_APP_TASK_run()  ◄─── PORTABLE
              │     └─→ EI_API_ADP_run()
              │     └─→ DEVICE_PROFILE_INTF_taskRun()
              └─→ Handle I/O operations
            }
```

### TM4C: Proposed Initialization Sequence
```
main()
  │
  ├─→ HWAL_init()
  │     └─→ Initialize hardware abstraction layer
  │
  ├─→ DEVICE_PROFILE_INTF_init()
  │     └─→ Load device profile (unchanged)
  │
  ├─→ EI_APP_TASK_init()
  │     ├─→ EI_API_ADP_new(1)  ◄─── PORTABLE
  │     │     └─→ Create adapter instance
  │     │
  │     ├─→ DEVICE_PROFILE_CFG_init()  ◄─── PORTABLE
  │     │     └─→ Load configuration
  │     │
  │     ├─→ TM4C_EI_APP_TASK_stackInit()  ◄─── NEW FUNCTION
  │     │     ├─→ Get TM4C config (TM4C_GetHwConfig())
  │     │     ├─→ Get MAC address (TM4C_BOARD_getMacAddr())
  │     │     ├─→ TM4C_Eth_MAC_init()  ◄─── NEW
  │     │     │     └─→ Initialize EMAC registers
  │     │     │     └─→ Set up DMA descriptors
  │     │     ├─→ TM4C_Eth_PHY_init()  ◄─── NEW
  │     │     │     └─→ Initialize PHY via MDIO
  │     │     └─→ lwip_init()  ◄─── EXISTING (standard lwIP)
  │     │           ├─→ netif_add(&netif, ...)
  │     │           └─→ netif_set_up(&netif)
  │     │
  │     ├─→ EI_API_CIP_NODE_new()  ◄─── PORTABLE
  │     │     └─→ Create CIP node
  │     │
  │     ├─→ DEVICE_PROFILE_INTF_taskInit()  ◄─── PORTABLE
  │     │     └─→ Initialize profile CIP objects
  │     │
  │     └─→ EI_API_ADP_init(adapter, params)  ◄─── PORTABLE
  │           └─→ Configure adapter parameters
  │
  └─→ EI_APP_TASK_main() (Main loop in thread)
        └─→ while(1) {
              ├─→ EI_API_ADP_run()  ◄─── PORTABLE
              ├─→ DEVICE_PROFILE_INTF_taskRun()  ◄─── PORTABLE
              └─→ Handle I/O operations
            }
```

---

## Data Flow Diagram

### AM64x: Packet Reception Path
```
┌────────────────────────────────────────────────────────────┐
│ Ethernet RJ45 Connector                                    │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ Ethernet PHY (Physical Layer Transceiver)                  │
│ - Converts serial to parallel                              │
│ - Handles collision detection                              │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ EMAC (Ethernet MAC - Hardware)                             │
│ - Frames to DMA buffers                                    │
│ - CRC checking                                             │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ PRU-ICSS (Real-Time Processor)                             │
│ - PRU Firmware handles:                                    │
│   • Real-time protocol processing                          │
│   • Packet filtering                                       │
│   • DMA management                                         │
│   • Interrupt handling                                     │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ lwIP Stack (Linux Networking)                              │
│ - ARP, IP, ICMP processing                                 │
│ - lwIP callbacks                                           │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ EtherNet/IP Stack (EI_API_ADP_*)                           │
│ - ENIP protocol parsing                                    │
│ - CIP message handling                                     │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ Device Profile (Generic or Discrete I/O)                  │
│ - CIP object callbacks                                     │
│ - Application I/O handling                                 │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ Application Callback                                       │
│ - Update internal state                                    │
│ - Queue response                                           │
└────────────────────────────────────────────────────────────┘
```

### TM4C: Packet Reception Path (New)
```
┌────────────────────────────────────────────────────────────┐
│ Ethernet RJ45 Connector                                    │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ Ethernet PHY (Standard MII/RMII PHY)                       │
│ - Converts serial to parallel                              │
│ - Handles collision detection                              │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ TM4C EMAC (Ethernet MAC - Hardware)                        │
│ - Frames to DMA buffers                                    │
│ - CRC checking                                             │
│ - Generates RX interrupt                                   │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ TM4C Cortex-M4 CPU (Processing)                            │
│ - RX ISR handler (tm4c_eth_mac_isr)                        │
│ - Read DMA descriptor                                      │
│ - Get packet buffer pointer & length                       │
│ - Call lwIP input (tcpip_input)                            │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ lwIP Stack (Full Software Implementation)                  │
│ - ARP, IP, ICMP processing in SW                           │
│ - Call registered callbacks                                │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ EtherNet/IP Stack (EI_API_ADP_*)                           │
│ - ENIP protocol parsing (same as AM64x)                    │
│ - CIP message handling (same as AM64x)                     │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ Device Profile (Generic or Discrete I/O)                  │
│ - CIP object callbacks (same as AM64x)                     │
│ - Application I/O handling (same as AM64x)                 │
└────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────┐
│ Application Callback                                       │
│ - Update internal state                                    │
│ - Queue response (same as AM64x)                           │
└────────────────────────────────────────────────────────────┘
```

**Key Differences:**
- ✅ `lwIP Stack` moved from PRU firmware to Cortex-M4 software
- ✅ `TM4C EMAC` replaces PRU-ICSS MAC handling
- ✅ Rest of stack remains **identical**

---

## Portability Matrix

```
┌──────────────────────────────────────────────────────────────────┐
│ Component              │ AM64x      │ TM4C       │ Effort       │
├──────────────────────────────────────────────────────────────────┤
│ Device Profiles        │ ✅ Source  │ ✅ Reuse   │ 0 days       │
│ CIP Protocol           │ ✅ Source  │ ✅ Reuse   │ 0 days       │
│ EtherNet/IP Stack      │ ✅ Source  │ ✅ Reuse   │ 0 days       │
│ Configuration Mgmt     │ ✅ Source  │ ✅ Reuse   │ 0 days       │
│ Web Server             │ ✅ Source  │ ✅ Reuse   │ 0 days       │
├──────────────────────────────────────────────────────────────────┤
│ OSAL (OS abstraction)  │ ⚠️ Partial │ ⚠️ Check   │ 1-3 days     │
│ lwIP Stack             │ ⚠️ Partial │ ⚠️ Reuse   │ 0 days       │
│ HWAL (HW abstraction)  │ ⚠️ Partial │ ⚠️ Adapt   │ 3-5 days     │
├──────────────────────────────────────────────────────────────────┤
│ MAC Address Retrieval  │ ❌ Custom  │ ❌ Custom  │ 1-3 days     │
│ PRU-ICSS Init          │ ✅ Source  │ ❌ Remove  │ Replace      │
│ lwIP netif Adapter     │ ✅ Source  │ ❌ Create  │ 3-5 days     │
│ Ethernet MAC Driver    │ ✅ Source  │ ❌ Create  │ 7-14 days    │
│ Ethernet PHY Driver    │ ✅ Source  │ ❌ Create  │ 2-5 days     │
└──────────────────────────────────────────────────────────────────┘

Legend:
  ✅ Source    = Available in AM64x, directly reusable
  ⚠️ Partial  = Available but may need adaptation
  ❌ Custom   = Must create custom implementation
```

---

## Hardware Comparison Table

```
┌─────────────────────────┬──────────────────┬──────────────────┐
│ Feature                 │ AM64x            │ TM4C             │
├─────────────────────────┼──────────────────┼──────────────────┤
│ CPU Core                │ Cortex-R5F       │ Cortex-M4        │
│ Speed                   │ 400-1000 MHz     │ 50-150 MHz       │
│ PRU Subsystem           │ PRU-ICSS (2x)    │ None ❌          │
│ Ethernet MAC(s)         │ 2 (ICSS based)   │ 1 (std)          │
│ Ethernet PHY(s)         │ 2 (RGMII/MII)    │ 1 (MII/RMII)     │
│ Real-time Core          │ Dedicated PRU    │ Cortex-M4 + OS   │
│ Timer Options           │ IEP clock (PRU)  │ SysTick/GPT      │
│ EMAC Buffer             │ PRU firmware     │ Cortex-M4 SW     │
│ Interrupt Latency       │ <1µs (PRU)       │ 10-50µs (M4)     │
│ Flash (typical)         │ 512KB-2MB        │ 256KB-512KB      │
│ RAM (typical)           │ 256KB-512KB      │ 64KB-256KB       │
│ Industrial Grade        │ Yes              │ Partial          │
│ Real-time Guarantee     │ Yes              │ Best-effort      │
└─────────────────────────┴──────────────────┴──────────────────┘
```

---

## Code Size Estimate

```
Current (AM64x):
  ├─ Device Profiles         ~50KB (portable)
  ├─ EtherNet/IP Stack       ~150KB (portable)
  ├─ lwIP Stack              ~100KB (compatible)
  ├─ PRU Firmware            ~50KB (AM64x only - DELETE)
  ├─ AM64x Drivers           ~50KB (replace)
  └─ Total: ~400KB

New (TM4C):
  ├─ Device Profiles         ~50KB (reused)
  ├─ EtherNet/IP Stack       ~150KB (reused)
  ├─ lwIP Stack              ~100KB (reused)
  ├─ TM4C MAC Driver         ~20KB (new)
  ├─ TM4C PHY Driver         ~10KB (new)
  ├─ TM4C HWAL              ~15KB (new)
  ├─ TM4C lwIP netif         ~10KB (new)
  ├─ TM4C App/Board          ~20KB (new)
  ├─ OSAL/FreeRTOS           ~50KB (compatible)
  └─ Total: ~425KB (fits in most TM4C parts)
```

---

## Timeline Gantt Chart

```
Week  1 |████░░░░░░░░░░░░░░░░| Setup & Assessment
Week  2 |░░░░████░░░░░░░░░░░░| Ethernet MAC Driver (1/2)
Week  3 |░░░░░░░░████░░░░░░░░| Ethernet MAC Driver (2/2)
Week  4 |░░░░░░░░░░░░████░░░░| PHY Driver + lwIP netif
Week  5 |░░░░░░░░░░░░░░░░████| Test ARP/ICMP Ping
Week  6 |████░░░░░░░░░░░░░░░░| Adapt stackInit()
Week  7 |░░░░████░░░░░░░░░░░░| Test EtherNet/IP Discovery
Week  8 |░░░░░░░░████░░░░░░░░| Test CIP Communication
Week  9 |░░░░░░░░░░░░████░░░░| Device Profile Testing
Week 10 |░░░░░░░░░░░░░░░░████| Stability Testing
Week 11 |████░░░░░░░░░░░░░░░░| Performance Optimization
Week 12 |░░░░████░░░░░░░░░░░░| Documentation
Week 13 |░░░░░░░░████░░░░░░░░| Code Review & Fixes
Week 14 |░░░░░░░░░░░░████░░░░| Buffer & Contingency
Week 15 |░░░░░░░░░░░░░░░░████| Final Release

Legend: ████ = Focused work, ░░░░ = Background/prep, ████░ = Partial
```

---

## Decision Tree: What to Do First

```
START
  │
  ├─ Do you have lwIP support for TM4C?
  │   ├─ YES → Go to Step 2
  │   └─ NO → Get lwIP from LWIP.org or TivaWare, or port it (1-2 weeks)
  │
  ├─ Step 2: Can you run ARP/ICMP ping?
  │   ├─ YES → Go to Step 3
  │   └─ NO → Debug Ethernet MAC driver
  │           Return to MAC driver development
  │
  ├─ Step 3: Can EtherNet/IP scanner find device?
  │   ├─ YES → Go to Step 4
  │   └─ NO → Debug EI_API_ADP_init() parameters
  │           Return to stack initialization
  │
  ├─ Step 4: Can you read/write CIP objects?
  │   ├─ YES → Go to Step 5
  │   └─ NO → Debug device profile callbacks
  │           Return to device profile testing
  │
  ├─ Step 5: Does I/O match real hardware?
  │   ├─ YES → SUCCESS! ✅
  │   └─ NO → Debug I/O mappings
  │           Return to application code
  │
  └─ END: Production Testing & Optimization
```

---

## Risk Assessment

```
┌──────────────────────────┬──────────┬──────────────────────┐
│ Risk                     │ Severity │ Mitigation           │
├──────────────────────────┼──────────┼──────────────────────┤
│ MAC driver complexity    │ High     │ Start early, test    │
│ lwIP integration issues  │ Medium   │ Use TivaWare example │
│ Memory constraints       │ Medium   │ Profile code size    │
│ Performance insufficient │ Medium   │ Benchmark early      │
│ Real-time timing jitter  │ Low      │ Accept limitation    │
│ Stability under load     │ Medium   │ Stress testing       │
│ PTP time sync accuracy   │ Low      │ Use software fallback│
└──────────────────────────┴──────────┴──────────────────────┘
```

---

## Success Criteria Checklist

### Phase 1: Infrastructure Ready
- [ ] TM4C project compiles
- [ ] FreeRTOS runs
- [ ] UART console works
- [ ] lwIP library available

### Phase 2: Hardware Drivers Ready
- [ ] MAC driver compiles
- [ ] PHY driver compiles
- [ ] No memory corruption
- [ ] Interrupts fire

### Phase 3: Basic Connectivity
- [ ] `ping` from PC works
- [ ] MAC address correct
- [ ] Link status detected
- [ ] Packet counters increment

### Phase 4: EtherNet/IP Ready
- [ ] Scanner discovers device
- [ ] Identity response correct
- [ ] Capability bits set
- [ ] No protocol errors

### Phase 5: Full Operation
- [ ] Generic device profile works
- [ ] CIP reads/writes succeed
- [ ] I/O updates correctly
- [ ] 24-hour test passes

### Production Quality
- [ ] 1000+ connections tested
- [ ] Robustness: crash recovery
- [ ] Performance: meets spec
- [ ] Documentation: complete

