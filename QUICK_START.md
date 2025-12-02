# QUICK START - TM4C EtherNet/IP Porting

## 30-Second Answer

✅ **Yes, EtherNet/IP is well abstracted.**

🔴 **3 functions need replacing** (all hardware-specific):
1. `EI_API_ADP_pruicssInit()` - Initialize PRU (TM4C has no PRU)
2. `EI_API_ADP_pruicssStart()` - Start PRU firmware (not applicable)
3. `DRV_PRUICSS_getCfgParams()` - Get PRU config (replace with TM4C config)

✅ **Everything else is portable** (device profiles, CIP, EtherNet/IP stack)

📅 **Effort: 2.5-3.5 months** with 2-3 person team

---

## The One Function You MUST Rewrite

**Current (AM64x):**
```c
// app_task.c, line 552
static void EI_APP_TASK_stackInit(APP_SParams_t* pParam)
{
    EIP_SLoadParameter tParam;
    // ... setup PRU firmware pointers ...
    EI_API_ADP_pruicssInit(&tParam);  // ← Initializes PRU-ICSS
    EI_API_ADP_pruicssStart();         // ← Starts PRU processors
}
```

**New (TM4C):**
```c
// app_task.c, line 552 (with #ifdef TM4C)
#ifdef TM4C
static void EI_APP_TASK_stackInit(APP_SParams_t* pParam)
{
    // No PRU on TM4C!
    // Instead: initialize lwIP directly
    
    TM4C_Eth_MAC_init();              // Initialize EMAC hardware
    TM4C_Eth_PHY_init();              // Initialize PHY
    lwip_init();                      // Start lwIP stack
    netif_add(&netif, ...);           // Add network interface
    netif_set_up(&netif);             // Bring up interface
}
#endif
```

That's the core difference!

---

## What You're Actually Doing

```
PRU Firmware (handles everything on AM64x)
        ↓ (What you're replacing)
        ↓
lwIP Software Stack (handles on TM4C)
        + TM4C Ethernet MAC Driver (20KB, ~500 lines)
        + TM4C Ethernet PHY Driver (10KB, ~300 lines)
```

**The replacement:** Standard Ethernet driver (like any PC) + lwIP

---

## Core Components You Need

| Component | Status | Location | Effort |
|-----------|--------|----------|--------|
| **Ethernet MAC Driver** | ❌ Create | `tm4c/hal/tm4c_eth_mac.c` | 1-2 weeks |
| **PHY Driver** | ❌ Create | `tm4c/hal/tm4c_eth_phy.c` | 3-5 days |
| **lwIP Network Interface** | ❌ Create | `tm4c/config/tm4c_netif.c` | 3-5 days |
| **Hardware Init** | ⚠️ Adapt | `app_task.c` stackInit() | 1-2 days |
| **MAC Address Retrieval** | ⚠️ Adapt | `app_task.c` getMacAddr() | 1-3 days |
| Everything else | ✅ Reuse | As-is | 0 days |

---

## 3-Week Proof of Concept

### Week 1: Preparation
- [ ] Set up TM4C development environment
- [ ] Get lwIP compiling
- [ ] Study TM4C Ethernet MAC datasheet
- [ ] Review basic MAC driver tutorials

### Week 2: MAC Driver
- [ ] Implement TM4C EMAC initialization
- [ ] Implement TX (transmit) function
- [ ] Implement RX (receive) function
- [ ] Test with loopback packets

### Week 3: Integration & Test
- [ ] Create lwIP network interface adapter
- [ ] Connect MAC to lwIP
- [ ] **TARGET: `ping` from PC works** ✅
- [ ] Then continue with EtherNet/IP stack

**If ping works by week 3 → You're on track!**

---

## The 3 Binding Functions Explained

### 1. `EI_API_ADP_pruicssInit(tParam)`
**What it does:**
- Takes firmware pointers
- Loads firmware into PRU processors
- Configures hardware registers
- Returns when PRU is ready to run

**Why it fails on TM4C:**
- TM4C has no PRU

**Replace with:**
- Initialize TM4C EMAC registers
- Initialize PHY via MDIO
- Call `lwip_init()`

### 2. `EI_API_ADP_pruicssStart()`
**What it does:**
- Starts the PRU firmware running
- Begins packet processing

**Why it fails on TM4C:**
- No PRU to start

**Replace with:**
- Start Ethernet MAC interrupts
- Start lwIP task (if using separate task)
- lwIP already handles everything

### 3. `DRV_PRUICSS_getCfgParams()`
**What it does:**
- Returns PRU-ICSS configuration
- Provides firmware images
- Returns PHY handles

**Why it fails on TM4C:**
- No PRU-ICSS exists

**Replace with:**
- Return TM4C EMAC base address
- Return PHY configuration
- Return Ethernet handles

---

## What You DON'T Need to Change

```c
// These work EXACTLY the same on TM4C:

EI_API_ADP_new(1);                    // Create adapter ✅
EI_API_ADP_init(adapter, params);     // Configure adapter ✅
EI_API_ADP_run();                     // Main loop processing ✅

EI_API_CIP_NODE_new(&params);         // Create CIP node ✅
EI_API_CIP_*(...);                    // All CIP functions ✅

DEVICE_PROFILE_INTF_*(...);           // Device profiles ✅
GENERIC_DEVICE_*(...);                // Generic device ✅
DISCRETE_IO_DEVICE_*(...);            // Discrete I/O device ✅

// Device configuration, web server, everything else... ✅
```

---

## Files to Create

```
NEW FILES:
├── tm4c/hal/tm4c_eth_mac.c      ← MOST IMPORTANT
├── tm4c/hal/tm4c_eth_mac.h
├── tm4c/hal/tm4c_eth_phy.c
├── tm4c/hal/tm4c_eth_phy.h
├── tm4c/config/tm4c_netif.c
├── tm4c/config/tm4c_hwconfig.h
├── tm4c/drivers/tm4c_board.c
└── tm4c/drivers/tm4c_board.h

MODIFIED FILES:
├── app_task.c (add #ifdef TM4C in stackInit)
├── app.c (add TM4C includes)
├── app.h (add TM4C structures)
└── config/cfg_example.h (add TM4C board selection)
```

---

## Critical Path to Success

```
START
  ↓
Week 1: Environment Setup ✓
  ↓
Week 2: MAC Driver Development (main bottleneck)
  ↓
Week 3: Test ping ← CRITICAL CHECKPOINT
  │
  ├─ SUCCESS (ping works) → Continue to Week 4
  │
  └─ FAILURE (ping fails) → Debug MAC driver (may need extra weeks)
  
Week 4-5: lwIP & Stack Integration
  ↓
Week 6: Test EtherNet/IP Discovery ← CRITICAL CHECKPOINT
  │
  ├─ SUCCESS → Continue
  └─ FAILURE → Debug stack initialization
  
Week 7-8: Device Profile & CIP Testing ← CRITICAL CHECKPOINT
  │
  ├─ SUCCESS → Production testing
  └─ FAILURE → Debug device profile

Week 9-15: Optimization & Production Readiness
  ↓
DONE ✅
```

---

## Minimum Viable Product (MVP)

You're done MVP when this works:

```bash
$ ping 192.168.1.100
Reply from 192.168.1.100: bytes=32 time=1.5ms

$ ethernetip_scanner discover
Found device: Generic Device
  IP: 192.168.1.100
  Status: ✅ Online
```

And the device responds to CIP queries. That's it!

---

## Full Feature Checklist

- [ ] **ARP/ICMP:** Ping works
- [ ] **EtherNet/IP:** Scanner discovers device
- [ ] **CIP:** Read/write object attributes
- [ ] **Generic Device:** Profile working
- [ ] **Discrete I/O:** Profile working (optional initially)
- [ ] **Configuration:** Settings persist
- [ ] **Web Server:** HTTP interface works (optional initially)
- [ ] **Error Handling:** Graceful recovery
- [ ] **Performance:** Meets requirements
- [ ] **Stability:** 24-hour test passes

**For MVP:** First 3-4 items only

---

## Estimated Timeline

| Phase | Weeks | Effort | Go/No-Go |
|-------|-------|--------|----------|
| **Preparation** | 1 | Setup + learning | Basic |
| **MAC Driver** | 1-2 | High (complex) | **CRITICAL** |
| **lwIP & Integration** | 1 | Medium | **CRITICAL** |
| **EtherNet/IP Stack** | 1-2 | Medium | **CRITICAL** |
| **Testing & Debug** | 2-3 | Variable | Ongoing |
| **Optimization** | 1-2 | Variable | Nice-to-have |
| **Documentation** | 0.5 | Low | Final step |
| **TOTAL** | **8-11 weeks (MVP)** | - | - |
| **With full features** | **13-15 weeks** | - | - |

---

## One-Pager Reference

```
┌─────────────────────────────────────────────┐
│ EtherNet/IP to TM4C Porting - One Page      │
├─────────────────────────────────────────────┤
│                                             │
│ ✅ Is it abstracted? YES (80% portable)    │
│                                             │
│ ❌ What breaks?                             │
│   - EI_API_ADP_pruicssInit()                │
│   - EI_API_ADP_pruicssStart()               │
│   - DRV_PRUICSS_getCfgParams()              │
│                                             │
│ 🏗️ What to build:                          │
│   - Ethernet MAC driver (1-2 weeks)         │
│   - PHY driver (3-5 days)                   │
│   - lwIP netif adapter (3-5 days)           │
│                                             │
│ ⏱️ Total: 2.5-3.5 months (2-3 people)      │
│                                             │
│ ✅ Success: ping works (week 3-5)           │
│ ✅ Done: EtherNet/IP works (week 8-10)      │
│                                             │
│ 📚 Read: README_TM4C_PORTING.md first      │
│                                             │
└─────────────────────────────────────────────┘
```

---

## Next Actions

### Right Now (Today):
1. ✅ Read `README_TM4C_PORTING.md` (15 min)
2. ✅ Read `TM4C_TECHNICAL_GUIDE.md` (60 min)
3. ✅ Check this `QUICK_START.md` (5 min)

### This Week:
1. Get TM4C development board
2. Read TM4C Ethernet MAC datasheet
3. Set up development environment
4. Get lwIP compiling

### Next Week:
1. Start MAC driver development
2. Study existing MAC driver examples
3. Begin DMA descriptor setup

### Week 3:
1. Complete MAC driver
2. Test with lwIP
3. Get ping working ← **CHECKPOINT**

---

## Key Insights

1. **The PRU is the key difference:** AM64x has dedicated firmware. TM4C uses standard Ethernet + software lwIP stack.

2. **80% code reuse:** Device profiles, CIP protocol, application logic - all portable.

3. **MAC driver is critical path:** This is where you'll spend most time. Start here.

4. **lwIP is your friend:** It's standard, well-documented, works on TM4C.

5. **Start simple:** Get ping working first, then add EtherNet/IP.

6. **Performance will be lower:** That's okay for most industrial applications.

7. **Test incrementally:** Each milestone confirms you're on track.

---

## Do You Have Everything You Need?

- [x] ✅ Understanding of the abstraction level
- [x] ✅ List of binding functions to replace
- [x] ✅ Effort estimate
- [x] ✅ Timeline and milestones
- [x] ✅ File structure to create
- [x] ✅ Code examples (templates)
- [x] ✅ Testing strategy
- [x] ✅ Documentation roadmap

**You're ready to start! 🚀**

---

## Remember

> "The journey of a thousand miles begins with a single step." - Lao Tzu

Your first step: Implement the MAC driver and get lwIP running.

Your first milestone: Make ping work.

Your first victory: When your scanner sees the device.

---

## Support Documents

When you need more detail:

1. **Architecture Questions?** → `PORTING_ANALYSIS.md`
2. **Implementation Questions?** → `TM4C_TECHNICAL_GUIDE.md`
3. **Checklist & Roadmap?** → `TM4C_PORTING_CHECKLIST.md`
4. **Visual References?** → `VISUAL_REFERENCE.md`
5. **Complete Index?** → `INDEX.md`

---

**Good luck! You've got this! 💪**

*Last updated: December 2, 2025*  
*Base: Texas Instruments Industrial Communications SDK*  
*Target: TM4C Microcontroller Family*

