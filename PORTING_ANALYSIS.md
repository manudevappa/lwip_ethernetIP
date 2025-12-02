# EtherNet/IP Abstraction Analysis & TM4C Porting Guide

## 1. ABSTRACTION LEVEL ASSESSMENT

### Yes, EtherNet/IP IS Well Abstracted

The application code shows **good separation of concerns** with these abstraction layers:

```
┌─────────────────────────────────────────────────────────────────┐
│  Application Layer (Device Profiles, Web Server)                │
│  - Generic Device Profile                                        │
│  - Discrete I/O Device Profile                                   │
│  - CIP Protocol Layer (EI_API_CIP_*)                             │
├─────────────────────────────────────────────────────────────────┤
│  EtherNet/IP Stack Layer (EI_API_ADP_*)                          │
│  - Adapter initialization & configuration                        │
│  - Protocol handling (ENIP, CIP)                                 │
├─────────────────────────────────────────────────────────────────┤
│  HAL/OS Abstraction (OSAL, HWAL)                                 │
├─────────────────────────────────────────────────────────────────┤
│  Hardware-Specific Layer                                         │
│  - PRU-ICSS (Texas Instruments specific)                         │
│  - Ethernet PHY                                                   │
│  - MAC Address retrieval                                         │
│  - Drivers (UART, Flash, LED, I/O Expander)                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. KEY FUNCTIONS BINDING EtherNet/IP TO ETHERNET

### A. PRIMARY BINDING FUNCTIONS

#### **1. `EI_API_ADP_pruicssInit()` - Hardware Stack Initialization**
```c
Location: app_task.c, line 552
err = EI_API_ADP_pruicssInit(&tParam);
```
**What it does:** 
- Initializes the PRU-ICSS (Programmable Realtime Unit) with firmware
- Loads Ethernet PHY configuration
- Sets up MAC address, firmware pointers, and hardware handles
- **THIS IS THE MOST HARDWARE-DEPENDENT FUNCTION**

**Parameters passed:**
```c
typedef struct {
    uint8_t   ai8uMacAddr[6];              // MAC address
    uint32_t  pruIcssCfgId;                // PRU-ICSS system config ID
    PRUICSS_ConfigPtr pPruIcssCfg;         // PRU-ICSS configuration
    uint8_t*  pPru0Firmware;               // PRU0 firmware pointer
    uint32_t  pPru0FirmwareLength;         // PRU0 firmware length
    uint8_t*  pPru1Firmware;               // PRU1 firmware pointer
    uint32_t  pPru1FirmwareLength;         // PRU1 firmware length
    ETHPHY_ConfigPtr pEthPhyCfg[2];        // Ethernet PHY configs
    ETHPHY_Handle ethPhyHandle[2];         // Ethernet PHY handles
    uint32_t  mdioManualMode;              // MDIO manual mode flag
    // ... more fields
} EIP_SLoadParameter;
```

#### **2. `EI_API_ADP_pruicssStart()` - Start the Stack**
```c
Location: app_task.c, line 575
EI_API_ADP_pruicssStart();
```
**What it does:**
- Starts the EtherNet/IP stack processing
- Begins packet handling and protocol processing

#### **3. `EI_API_ADP_new()` - Create Adapter Instance**
```c
Location: app_task.c, line 260
adapter_s = EI_API_ADP_new(1);  // 1 = number of interfaces
```
**What it does:**
- Creates an EtherNet/IP adapter object
- Allocates memory for adapter structures

#### **4. `EI_API_ADP_init()` - Configure Adapter**
```c
Location: app_task.c, line 333
EI_API_ADP_init(adapter_s, initParams);
```
**What it does:**
- Initializes adapter with:
  - Task priorities
  - lwIP/TCP stack settings
  - PTP (Precision Time Protocol) parameters
  - LLDP (Link Layer Discovery Protocol) settings
  - DLL (Data Link Layer) parameters

#### **5. `EI_API_ADP_run()` - Main Processing Loop**
```c
Location: app_task.c, line 359
static void EI_APP_TASK_run(EI_API_CIP_NODE_T* cipNode)
{
    EI_API_ADP_run();  // Process EtherNet/IP stack
    DEVICE_PROFILE_INTF_taskRun(cipNode);  // Process device profile
}
```
**What it does:**
- Processes incoming/outgoing packets
- Handles protocol state machines
- Must be called cyclically in main loop

#### **6. `EI_API_ADP_setErrorHandlerFunc()` - Error Callback**
```c
Location: app_task.c, line 281
EI_API_ADP_setErrorHandlerFunc(EI_APP_TASK_stackErrorHandlerCb);
```
**What it does:**
- Registers error handler callback from stack

### B. SECONDARY BINDING FUNCTIONS

| Function | Purpose | Hardware Dependency |
|----------|---------|-------------------|
| `EI_API_ADP_getMacAddr()` | Get device MAC address | HIGH - requires board API |
| `EI_API_ADP_setAcdDelay()` | ARP conflict detection | MEDIUM |
| `EI_API_ADP_setTimeSyncSupported()` | Enable PTP timing | HIGH - requires PTP hardware |
| `EI_API_ADP_setQuickConnectSupported()` | Enable fast connection | LOW |
| `EI_API_ADP_setDlrSupervisorSupported()` | Device Level Ring support | HIGH - vendor specific |

### C. MAC ADDRESS RETRIEVAL (Hardware Specific)
```c
Location: app_task.c, line 600
error = DRV_BOARD_getMac(DRV_BOARD_eMACID_PORT_1, &pMacAddr);
```
**What it does:**
- Retrieves MAC address from hardware (typically EEPROM or SoC)
- On AM64x: reads from board drivers
- **On TM4C: Will need custom implementation**

---

## 3. ABSTRACTION BREAKDOWN: WHAT'S PORTABLE VS. NOT

### PORTABLE (Application Layer)
```
✅ Device profiles (Generic, Discrete I/O)
✅ CIP protocol definitions and callbacks
✅ Configuration management
✅ Web server service
✅ Error handling framework
✅ Non-volatile memory interface
```

### PARTIALLY PORTABLE (Adapter Layer)
```
⚠️  EI_API_ADP_init() - PORTABLE (configuration)
⚠️  EI_API_ADP_run() - PORTABLE (process loop)
⚠️  Task definitions - Need to adapt to TM4C RTOS
```

### NOT PORTABLE (Hardware Layer)
```
❌ EI_API_ADP_pruicssInit() - COMPLETELY HARDWARE SPECIFIC
   - Requires PRU-ICSS firmware loading
   - TM4C has NO PRU equivalent
   
❌ MAC address retrieval - Board specific
❌ Ethernet PHY handling - Needs TM4C PHY driver
❌ lwIP integration - May need adaptation
❌ OSAL/HWAL implementations - OS specific
```

---

## 4. PORTING STRATEGY TO TM4C

### Overview
TM4C (ARM Cortex-M4) is fundamentally different from AM64x (ARM Cortex-R5):
- **No PRU-ICSS** (PRU is TI-specific for industrial communication)
- **No dedicated real-time unit** (everything runs on Cortex-M4)
- **Different Ethernet MAC** (needs different driver)
- **Different clock/timing** (no IEP clock)

### Step 1: Core Kernel Components (MUST PORT)

#### 1a. Replace PRU-ICSS Initialization
Since TM4C has no PRU-ICSS, you'll need to handle Ethernet MAC directly:

**What you need:**
- TM4C Ethernet MAC driver
- Replace `EI_API_ADP_pruicssInit()` with direct MAC initialization
- Initialize lwIP without PRU firmware

**New approach:**
```c
// Pseudo-code for TM4C
typedef struct {
    uint8_t macAddress[6];
    uint32_t tm4cEthMacBase;        // Ethernet MAC register base
    uint32_t tm4cPhyAddr;           // PHY address on MDIO bus
    // Remove all PRU/ICSS fields
} TM4C_ENIP_HW_Params;

uint32_t TM4C_EI_API_hwInit(TM4C_ENIP_HW_Params* pParams)
{
    // 1. Initialize TM4C Ethernet MAC
    // 2. Initialize Ethernet PHY (likely DP83848 or DP83849)
    // 3. Configure DMA descriptors
    // 4. Return control to EI_API stack
}
```

#### 1b. OSAL/HAL Adaptation
Current code uses:
- `OSAL_*` functions (OS abstraction)
- `HWAL_*` functions (Hardware abstraction)
- `DRV_*` functions (Driver layer)

**For TM4C, you need:**
```c
// Implement these for TM4C
// Option A: Use existing OSAL/HWAL if compatible
// Option B: Create TM4C-specific implementations
```

#### 1c. MAC Address Retrieval
```c
// AM64x version:
error = DRV_BOARD_getMac(DRV_BOARD_eMACID_PORT_1, &pMacAddr);

// TM4C version (pseudo-code):
error = TM4C_DRV_BOARD_getMac(pMacAddr);
// Implementation options:
//   1. Read from EEPROM
//   2. Read from ROM (if available)
//   3. Use default MAC address in code
```

### Step 2: Hardware Support Requirements

| Component | AM64x | TM4C | Action |
|-----------|-------|------|--------|
| **Ethernet MAC** | PRU-ICSS embedded | TM4x built-in Ethernet | Implement TM4C MAC driver |
| **Ethernet PHY** | Via PRU firmware | Standard MII/RMII PHY | Use standard PHY driver |
| **RTOS** | FreeRTOS (generic) | FreeRTOS or TivaWare | May work as-is |
| **lwIP** | Ported to PRU-ICSS | Standard lwIP | Use standard lwIP |
| **MAC Address** | Board EEPROM | Board EEPROM/ROM | Add TM4C EEPROM/ROM driver |
| **PTP (optional)** | PRU-ICSS IEP | TM4C SysCtick | May not support (feature loss) |

### Step 3: Porting Phases

#### Phase 1: Create TM4C Abstraction Layer (2-3 weeks)
```
src/tm4c/
├── hal/
│   ├── tm4c_eth_mac.c       // Ethernet MAC driver
│   ├── tm4c_eth_mac.h
│   ├── tm4c_eth_phy.c       // PHY driver
│   └── tm4c_eth_phy.h
├── osal/
│   ├── tm4c_osal.c          // OS abstraction
│   └── tm4c_osal.h
├── drivers/
│   ├── tm4c_board.c         // Board-specific (MAC address, etc.)
│   ├── tm4c_board.h
│   ├── tm4c_uart.c
│   └── tm4c_uart.h
└── config/
    └── tm4c_hwconfig.h      // Hardware configuration
```

#### Phase 2: Adapt lwIP Network Interface (1-2 weeks)
```c
// Create netif implementation for TM4C
static err_t tm4c_netif_init(struct netif *netif)
{
    // Initialize lwIP netif structure
    // Point to TM4C MAC functions:
    netif->linkoutput = tm4c_eth_transmit;
    // Create RX thread/task
    return ERR_OK;
}

// RX path: TM4C ISR -> lwIP pbuf -> EI_API stack
// TX path: EI_API stack -> lwIP -> TM4C MAC
```

#### Phase 3: Replace PRU-ICSS Initialization (1-2 weeks)
```c
// In app_task.c, replace stackInit:

#ifdef AM64X
    err = EI_API_ADP_pruicssInit(&tParam);
    EI_API_ADP_pruicssStart();
#elif TM4C
    err = TM4C_EI_API_hwInit(&tm4c_params);
    // Direct to lwIP/stack initialization
#endif
```

#### Phase 4: Test & Debug (2-4 weeks)
- Test basic connectivity (ARP, ICMP ping)
- Test EtherNet/IP protocol (registration, capabilities)
- Test CIP communication
- Test device profiles
- Performance tuning (may not reach real-time performance of AM64x)

### Step 4: Known Limitations/Challenges

| Issue | Impact | Solution |
|-------|--------|----------|
| **No real-time scheduling** | May miss time-critical packets | Use TM4C interrupt prioritization carefully |
| **No PTP hardware support** | No precise time sync | Implement software PTP (less accurate) or remove feature |
| **Single core** | Cannot split I/O and protocol processing | Performance may be lower |
| **Limited flash/RAM** | May not fit full feature set | Select lighter device profiles |
| **No PRU firmware** | Significantly different low-level stack | Must rely on standard Ethernet MAC + lwIP |

---

## 5. MINIMUM VIABLE PRODUCT (MVP) FOR TM4C

To get a working EtherNet/IP adapter on TM4C, you MUST implement:

### Required:
1. **TM4C Ethernet MAC driver** ✓
   - Initialize EMAC
   - Handle DMA descriptors
   - RX/TX operations

2. **Ethernet PHY driver** ✓
   - MII/RMII interface
   - Link status detection
   - Auto-negotiation

3. **lwIP network interface** ✓
   - Connect TM4C MAC to lwIP
   - RX packet handling
   - TX packet queuing

4. **OSAL/Task scheduler** ✓
   - FreeRTOS (already in use, good choice)
   - Task creation/switching

5. **MAC address source** ✓
   - Bootloader, EEPROM, or hardcoded

### Optional (Feature Loss):
- PTP time synchronization (keep software fallback)
- DLR (Device Level Ring)
- Some advanced CIP extensions

---

## 6. REFERENCE FUNCTION CALL HIERARCHY

```
main()
 ├─ HWAL_init()                           // Hardware abstraction layer
 ├─ DEVICE_PROFILE_INTF_init()            // Device profiles (portable)
 ├─ EI_APP_TASK_init()                    // Application init
 │   ├─ EI_API_ADP_new()                  // Create adapter (portable)
 │   ├─ DEVICE_PROFILE_CFG_init()         // Config init (portable)
 │   ├─ EI_APP_TASK_stackInit()           // ⚠️ HARDWARE DEPENDENT
 │   │   ├─ EI_API_ADP_pruicssInit()      // ❌ REPLACE FOR TM4C
 │   │   ├─ EI_API_ADP_pruicssStart()     // ❌ REPLACE FOR TM4C
 │   │   └─ DRV_PRUICSS_getCfgParams()    // ❌ REPLACE FOR TM4C
 │   ├─ EI_API_CIP_NODE_new()             // Create CIP node (portable)
 │   ├─ DEVICE_PROFILE_INTF_taskInit()    // Profile task init (portable)
 │   └─ EI_API_ADP_init()                 // Configure adapter (portable)
 │
 └─ EI_APP_TASK_main()                    // Main loop
     └─ EI_APP_TASK_run()                 // Cyclic run
         ├─ EI_API_ADP_run()              // Stack processing (portable)
         └─ DEVICE_PROFILE_INTF_taskRun() // Profile processing (portable)
```

---

## 7. FILES TO MODIFY/CREATE FOR TM4C PORT

### Modify (add #ifdef guards):
- `app.c` / `app.h` - Add TM4C config structures
- `app_task.c` - Replace stackInit() for TM4C
- `config/cfg_example.h` - Add TM4C board selection

### Create New:
- `hal/tm4c_eth_mac.c/.h` - MAC driver
- `hal/tm4c_eth_phy.c/.h` - PHY driver
- `osal/tm4c_osal.c/.h` - OS adaptation (if needed)
- `drivers/tm4c_board.c/.h` - Board drivers
- `config/tm4c/` - TM4C-specific configs

### Can Reuse As-Is:
- Device profiles (generic_device/, discrete_io_device/)
- Configuration framework (device_profiles/common/)
- Application layer (services/)
- Most of OSAL/lwIP if compatible

---

## 8. EFFORT ESTIMATE

| Task | Effort | Notes |
|------|--------|-------|
| Setup TM4C project structure | 1 week | |
| Implement Ethernet MAC driver | 2-3 weeks | Depends on TM4C datasheet complexity |
| Implement Ethernet PHY driver | 1-2 weeks | Standard MII/RMII procedures |
| lwIP network interface | 1 week | Connect MAC to lwIP |
| OSAL/HAL adaptation | 1-2 weeks | Check compatibility first |
| MAC address retrieval | 3-5 days | Read from EEPROM/ROM |
| Initial testing (ARP/ICMP) | 1 week | Debugging communication |
| EtherNet/IP protocol testing | 2-3 weeks | Full stack integration |
| Performance optimization | 1-2 weeks | May not reach AM64x speeds |
| **Total** | **10-15 weeks** | ~2.5-3.5 months |

---

## 9. RECOMMENDED NEXT STEPS

1. **Analyze TM4C Ethernet MAC capabilities**
   - Review TM4C datasheet Ethernet section
   - Check if lwIP already has TM4C support

2. **Check for existing TM4C Ethernet drivers**
   - TivaWare SDK (TI's MCU driver library)
   - Third-party Ethernet MAC drivers

3. **Set up minimal lwIP example on TM4C**
   - Get basic ping working
   - Verify DMA/IRQ setup

4. **Start with Generic Device profile (simpler)**
   - Don't attempt Discrete I/O first
   - Get basic CIP communication working

5. **Plan for performance constraints**
   - Real-time responsiveness will be lower than AM64x
   - May need to adjust scan times/packet priorities

