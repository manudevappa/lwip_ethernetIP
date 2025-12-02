# TM4C EtherNet/IP Port - Technical Implementation Guide

## Executive Summary

**The EtherNet/IP stack IS well abstracted at the application level.**

The key binding functions are:
1. **`EI_API_ADP_pruicssInit()`** - HARDWARE SPECIFIC (must replace)
2. **`EI_API_ADP_pruicssStart()`** - HARDWARE SPECIFIC (must replace)  
3. **`DRV_BOARD_getMac()`** - BOARD SPECIFIC (must adapt)
4. **`EI_API_ADP_init()` & `EI_API_ADP_run()`** - PORTABLE (keep as-is)

Everything else in device profiles, CIP protocol, and application logic is **100% portable**.

---

## Part 1: Hardware Architecture Differences

### AM64x Stack Architecture
```
┌─────────────────────────────────────────────────┐
│           EtherNet/IP Stack (EI_API)            │
│  - Adapter management (EI_API_ADP_*)            │
│  - CIP protocol (EI_API_CIP_*)                  │
│  - lwIP integration                             │
├─────────────────────────────────────────────────┤
│    PRU-ICSS Firmware Layer                      │
│  - Handles Ethernet MAC operations              │
│  - Real-time packet processing                  │
│  - PRU0 & PRU1 cooperative processing           │
├─────────────────────────────────────────────────┤
│         Ethernet PHY (Industrial)               │
│  - RGMII / MII interface                        │
│  - Dual port capability                         │
└─────────────────────────────────────────────────┘
```

### TM4C Stack Architecture (Simplified)
```
┌─────────────────────────────────────────────────┐
│           EtherNet/IP Stack (EI_API)            │
│  - Adapter management (EI_API_ADP_*)            │
│  - CIP protocol (EI_API_CIP_*)                  │
│  - lwIP integration                             │
├─────────────────────────────────────────────────┤
│    lwIP Network Stack                           │
│  - Handled by standard lwIP library             │
│  - Custom netif for TM4C MAC                    │
├─────────────────────────────────────────────────┤
│    TM4C Ethernet MAC Driver                     │
│  - DMA-based packet handling                    │
│  - Interrupt-driven RX/TX                       │
├─────────────────────────────────────────────────┤
│         Ethernet PHY (Standard)                 │
│  - MII interface only (RMII possible)           │
│  - Single port                                  │
└─────────────────────────────────────────────────┘
```

### Key Differences:
| Aspect | AM64x | TM4C | Challenge |
|--------|-------|------|-----------|
| **MAC Control** | PRU Firmware | Cortex-M4 CPU | CPU must manage DMA + protocol |
| **Real-time Guarantee** | PRU real-time core | Best-effort | May drop packets under load |
| **Packet Rate** | ~100,000 pps (high) | ~10,000 pps (lower) | Performance degradation |
| **Time Sync (PTP)** | IEP hardware clock | SysTick | Timing accuracy ↓ |
| **Determinism** | Predictable timing | Software dependent | Jitter increases |

---

## Part 2: The Critical Binding Function

### Current Implementation (AM64x)

**File: `app_task.c`, lines 552-584**

```c
static void EI_APP_TASK_stackInit(APP_SParams_t* pParam)
{
    uint32_t err;
    EIP_SLoadParameter tParam;

    DRV_PRUICSS_ConfigParams_t* pPruIcssCfgParams = DRV_PRUICSS_getCfgParams();

    OSAL_MEMORY_memset(&tParam, 0, sizeof(EIP_SLoadParameter));
    OSAL_MEMORY_memcpy(tParam.ai8uMacAddr, EI_APP_TASK_macAddress, 6);

    // Copy PRU firmware pointers and configuration
    tParam.pruIcssCfgId = pPruIcssCfgParams->sysConfigId;
    tParam.pPruIcssCfg = (PRUICSS_ConfigPtr) pPruIcssCfgParams->pPruIcssCfg;
    tParam.pPru0Firmware = pPruIcssCfgParams->pru[0].pFirmware;
    tParam.pPru0FirmwareLength = pPruIcssCfgParams->pru[0].frmLength;
    tParam.pPru1Firmware = pPruIcssCfgParams->pru[1].pFirmware;
    tParam.pPru1FirmwareLength = pPruIcssCfgParams->pru[1].frmLength;
    
    // ... more firmware/config setup ...

    // THIS IS WHERE THE HARDWARE INITIALIZATION HAPPENS
    err = EI_API_ADP_pruicssInit(&tParam);  // ← Hardware-dependent call
    if (err) {
        printf("\nStack Init Error: 0x%8.8x", err);
        return;
    }

    // Start the PRU processors
    EI_API_ADP_pruicssStart();  // ← Hardware-dependent call

    return;
}
```

### What This Function Does (AM64x):

1. **Gets PRU-ICSS configuration** from board drivers
2. **Loads firmware** into PRU0 and PRU1 processors
3. **Configures Ethernet PHY** for dual-port RGMII operation
4. **Initializes DMA descriptors** on the PRU
5. **Starts PRU processors** running the firmware
6. **Hands off to firmware** - PRU handles all Ethernet operations

### Why This Doesn't Work on TM4C:

- ❌ No PRU processors exist on TM4C
- ❌ No PRU firmware to load
- ❌ Can't offload to another processor
- ❌ Cortex-M4 must handle everything

---

## Part 3: TM4C Implementation Strategy

### Option 1: Minimal lwIP Integration (Recommended)

```c
// File: src/tm4c/app_task_tm4c.c

#include "lwip/init.h"
#include "lwip/netif.h"
#include "lwip/tcpip.h"
#include "tm4c_netif.h"
#include "tm4c_eth_mac.h"

// Network interface globals
static struct netif g_netif;
static ip_addr_t g_ip, g_mask, g_gw;

/**
 * Initialize the EtherNet/IP stack for TM4C
 * 
 * This replaces EI_APP_TASK_stackInit for TM4C
 * 
 * Key differences from AM64x:
 * - No firmware to load
 * - lwIP does protocol handling (not PRU)
 * - Cortex-M4 manages everything
 */
static void TM4C_EI_APP_TASK_stackInit(APP_SParams_t* pParam)
{
    uint32_t err;

    // Step 1: Initialize the TM4C Ethernet MAC
    // This sets up DMA descriptors, interrupts, and hardware
    err = TM4C_Eth_MAC_init();
    if (err != 0) {
        printf("ERROR: TM4C Ethernet MAC init failed: 0x%x\n", err);
        return;
    }

    // Step 2: Initialize lwIP stack
    // This must happen AFTER MAC is ready
    lwip_init();

    // Step 3: Set default IP address configuration
    // Note: EtherNet/IP can operate with DHCP or static IP
    // For this example, using DHCP defaults
    g_ip.addr = IPADDR_ANY;      // Will use DHCP or 169.254.x.x (link-local)
    g_mask.addr = IPADDR_ANY;
    g_gw.addr = IPADDR_ANY;

    // Step 4: Add network interface to lwIP
    // This connects the TM4C Ethernet MAC to the lwIP stack
    netif_add(&g_netif, &g_ip, &g_mask, &g_gw, 
              NULL,                    // No state pointer needed
              tm4c_netif_init,         // Init callback
              tcpip_input);            // Input callback

    // Step 5: Make this the default network interface
    netif_set_default(&g_netif);

    // Step 6: Bring up the interface
    netif_set_up(&g_netif);

    // Step 7: Optional - Start DHCP for auto IP assignment
    // dhcp_start(&g_netif);

    printf("TM4C EtherNet/IP Stack Initialized\n");
    printf("MAC Address: %02x:%02x:%02x:%02x:%02x:%02x\n",
           g_netif.hwaddr[0], g_netif.hwaddr[1], g_netif.hwaddr[2],
           g_netif.hwaddr[3], g_netif.hwaddr[4], g_netif.hwaddr[5]);

    return;
}
```

### Option 2: Using Existing HWAL Layer

If your OSAL/HWAL (Hardware Abstraction Layer) is generic enough:

```c
// File: src/tm4c/tm4c_hwal.c

#include "hwal.h"
#include "lwip/netif.h"

// Implement HWAL callbacks for TM4C
uint32_t HWAL_init(void)
{
    // 1. Initialize TM4C hardware
    TM4C_init_clocks();
    TM4C_init_gpio();
    
    // 2. Initialize Ethernet MAC
    TM4C_Eth_MAC_init();
    
    // 3. Initialize Ethernet PHY
    TM4C_Eth_PHY_init();
    
    return 0;
}

// HWAL can provide generic lwIP integration
struct netif* HWAL_netif_get(void)
{
    return &g_netif;
}
```

---

## Part 4: Critical MAC Address Function

### Current (AM64x):

```c
// File: app_task.c, lines 600-618
static uint8_t* EI_APP_TASK_getMacAddr(void)
{
#ifndef _DEBUG_USE_CUSTOM_MAC_ADDRESS
    uint8_t* pMacAddr = NULL;
    uint32_t error = DRIVERS_eERR_GENERALERROR;

    // Read from board-specific location
    error = DRV_BOARD_getMac(DRV_BOARD_eMACID_PORT_1, &pMacAddr);

    if (DRIVERS_eERR_NOERROR == error) {
        OSAL_MEMORY_memcpy(EI_APP_TASK_macAddress, pMacAddr, 6);
    }
#endif
    return EI_APP_TASK_macAddress;
}
```

### TM4C Version - Option A (Hardcoded):

```c
// File: tm4c/drivers/tm4c_board.c

// Define a default MAC address (must be unique!)
// In production, this should come from EEPROM or OTP
static uint8_t tm4c_mac_address[] = {
    0x00, 0x1A, 0xB0, // Texas Instruments OUI
    0x12, 0x34, 0x56  // Device-specific (change for each board!)
};

uint8_t* TM4C_BOARD_getMacAddr(void)
{
    return tm4c_mac_address;
}
```

### TM4C Version - Option B (From EEPROM):

```c
// File: tm4c/drivers/tm4c_board.c

#include "tm4c_i2c_eeprom.h"

uint8_t* TM4C_BOARD_getMacAddr(void)
{
    static uint8_t mac_addr[6];
    static bool initialized = false;

    if (!initialized) {
        // Read MAC from I2C EEPROM at address 0x50, offset 0
        uint32_t err = TM4C_I2C_EEPROM_read(0x50, 0, mac_addr, 6);
        
        if (err != 0) {
            // Fallback to default if EEPROM read fails
            printf("WARNING: Failed to read MAC from EEPROM, using default\n");
            mac_addr[0] = 0x00;
            mac_addr[1] = 0x1A;
            mac_addr[2] = 0xB0;
            mac_addr[3] = 0x00;
            mac_addr[4] = 0x00;
            mac_addr[5] = 0x01;
        }
        
        initialized = true;
    }

    return mac_addr;
}
```

### Integration in app_task.c:

```c
#ifdef AM64X
    #define EI_APP_TASK_getMacAddr   DRV_BOARD_getMacAddr
#elif TM4C
    #define EI_APP_TASK_getMacAddr   TM4C_BOARD_getMacAddr
#endif

// or modify the actual function:
static uint8_t* EI_APP_TASK_getMacAddr(void)
{
#if defined(AM64X)
    // ... AM64x version ...
#elif defined(TM4C)
    return TM4C_BOARD_getMacAddr();
#endif
}
```

---

## Part 5: The Portable Core Functions

These require **NO CHANGES** for TM4C:

### EI_API_ADP_new() - Create Adapter
```c
// app_task.c, line 260
adapter_s = EI_API_ADP_new(1);  // 1 = number of interfaces
```
✅ This works identically on both platforms

### EI_API_ADP_init() - Configure Adapter
```c
// app_task.c, line 333
EI_API_ADP_SInit_t initParams = {0};
initParams.cip.maxInstanceNum = 256;
initParams.dll.taskPrioCyclicIo = pParam->adapter.taskPrioCyclicIo;
// ... more parameters ...
EI_API_ADP_init(adapter_s, initParams);
```
✅ This works identically on both platforms

### EI_API_ADP_run() - Main Loop Processing
```c
// app_task.c, line 359
static void EI_APP_TASK_run(EI_API_CIP_NODE_T* cipNode)
{
    EI_API_ADP_run();  // Process stack
    DEVICE_PROFILE_INTF_taskRun(cipNode);  // Process profile
}
```
✅ This works identically on both platforms - **just call it in a periodic task**

### EI_API_CIP_NODE_new() - Create CIP Node
```c
// app_task.c, line 312
cipNode_s = EI_API_CIP_NODE_new(&pParam->cip);
```
✅ This works identically on both platforms

---

## Part 6: Device Profile Integration

All device profiles work **WITHOUT CHANGES** on TM4C:

```
✅ GENERIC_DEVICE_init()
✅ GENERIC_DEVICE_run()
✅ GENERIC_DEVICE_CFG_*()
✅ DISCRETE_IO_DEVICE_init()
✅ DISCRETE_IO_DEVICE_run()
✅ DISCRETE_IO_DEVICE_CFG_*()
```

No changes needed because they only use:
- `EI_API_ADP_*` functions (portable)
- `EI_API_CIP_*` functions (portable)
- Configuration data structures (portable)

---

## Part 7: Step-by-Step Integration Guide

### Stage 1: Minimal lwIP (Proof of Concept)

**Goal: Get ARP/ICMP ping working**

```c
// tm4c/main.c
#include "lwip/init.h"
#include "lwip/netif.h"
#include "lwip/tcpip.h"
#include "tm4c_netif.h"

void main(void)
{
    // Initialize FreeRTOS
    OSAL_init();
    
    // Initialize TM4C hardware
    TM4C_init();
    
    // Initialize Ethernet MAC
    TM4C_Eth_MAC_init();
    
    // Initialize lwIP
    lwip_init();
    
    // Create network interface
    struct netif netif;
    ip_addr_t ip = {IPADDR_ANY};
    netif_add(&netif, &ip, &ip, &ip, NULL, tm4c_netif_init, tcpip_input);
    netif_set_up(&netif);
    
    // Now your Cortex-M4 is a valid Ethernet interface!
    // Test with: ping <device_ip>
    
    // Main loop
    while(1) {
        sys_check_timeouts();
        sys_sem_signal(NULL);
    }
}
```

**Result:** If ping works → lwIP is ready

### Stage 2: Add EtherNet/IP Stack

**Goal: EtherNet/IP registration (CIP identity)**

```c
void main(void)
{
    // ... lwIP initialization (from Stage 1) ...
    
    // Initialize EtherNet/IP stack
    APP_SParams_t appParams;
    // ... configure params ...
    
    adapter_s = EI_API_ADP_new(1);
    EI_API_ADP_init(adapter_s, initParams);
    
    cipNode_s = EI_API_CIP_NODE_new(&appParams.cip);
    DEVICE_PROFILE_INTF_taskInit(adapter_s, cipNode_s);
    
    // Main loop
    while(1) {
        EI_API_ADP_run();  // Process EtherNet/IP
        DEVICE_PROFILE_INTF_taskRun(cipNode_s);
        
        sys_check_timeouts();  // lwIP timeouts
    }
}
```

**Result:** EtherNet/IP scanner can discover device

### Stage 3: Add Device Profile

**Goal: CIP communication and data exchange**

```c
void main(void)
{
    // ... Stages 1 & 2 ...
    
    // Device profile already initialized in Stage 2
    // Just update main loop to handle I/O
    
    while(1) {
        // Read inputs
        uint32_t inputs = DRV_GPIO_read(GPIO_INPUT_PORT);
        
        // Update CIP assembly data
        EI_API_CIP_setAttr_*(cipNode_s, classId, instanceId, attrId, value);
        
        // Process stack
        EI_API_ADP_run();
        DEVICE_PROFILE_INTF_taskRun(cipNode_s);
        
        // Write outputs
        DRV_GPIO_write(GPIO_OUTPUT_PORT, outputs);
    }
}
```

**Result:** Full EtherNet/IP device with I/O

---

## Part 8: File Structure for TM4C Port

```
ethernetip_adapter_demo/
├── app.c                           /* Portable - no changes */
├── app.h                           /* Add TM4C section */
├── app_task.c                      /* Add #ifdef TM4C for stackInit */
│
├── device_profiles/                /* Portable - no changes */
│   ├── generic_device/
│   ├── discrete_io_device/
│   └── common/
│
├── config/                         /* Mostly portable */
│   ├── cfg_example.h              /* Add TM4C board selection */
│   ├── profile/                   /* Portable */
│   ├── stack/                     /* Portable */
│   └── board/                     /* Add tm4c/ subfolder */
│       ├── am64x-evm/
│       ├── am64x-evm-exp-dp83826/
│       └── tm4c/                  /* NEW */
│           └── cfg_board.h        /* TM4C board config */
│
├── drivers/                        /* Mostly portable */
│   ├── drivers.c
│   └── drivers.h
│
└── tm4c/                          /* NEW - All TM4C specific */
    ├── hal/
    │   ├── tm4c_eth_mac.c        /* Ethernet MAC driver */
    │   ├── tm4c_eth_mac.h
    │   ├── tm4c_eth_phy.c        /* PHY driver */
    │   ├── tm4c_eth_phy.h
    │   └── tm4c_hwal.c           /* Hardware abstraction */
    │
    ├── drivers/
    │   ├── tm4c_board.c          /* Board utilities */
    │   ├── tm4c_board.h
    │   ├── tm4c_gpio.c           /* GPIO driver */
    │   └── tm4c_gpio.h
    │
    ├── config/
    │   ├── tm4c_hwconfig.h       /* Hardware configuration */
    │   └── tm4c_netif.c          /* lwIP network interface */
    │
    └── app/
        ├── tm4c_app_task.c       /* Modified app_task for TM4C */
        └── tm4c_main.c           /* Entry point */
```

---

## Part 9: Header Files Template

### tm4c_eth_mac.h
```c
#ifndef TM4C_ETH_MAC_H
#define TM4C_ETH_MAC_H

#include <stdint.h>

#define TM4C_ETH_MAX_PACKET_SIZE  1500
#define TM4C_ETH_NUM_RX_DESC      32
#define TM4C_ETH_NUM_TX_DESC      32

typedef struct {
    uint8_t* buffer;
    uint16_t length;
    uint16_t flags;
} TM4C_Eth_Descriptor_t;

uint32_t TM4C_Eth_MAC_init(void);
void TM4C_Eth_MAC_send(const uint8_t* data, uint16_t length);
uint8_t* TM4C_Eth_MAC_recv(uint16_t* length);
void TM4C_Eth_MAC_isr(void);

#endif
```

### tm4c_netif.h
```c
#ifndef TM4C_NETIF_H
#define TM4C_NETIF_H

#include "lwip/netif.h"

err_t tm4c_netif_init(struct netif *netif);
err_t tm4c_netif_add(struct netif *netif);

#endif
```

---

## Part 10: Testing Checklist

### After MAC driver only:
```
[ ] MAC transmits test packet
[ ] MAC receives test packet
[ ] DMA interrupts fire correctly
[ ] No memory corruption (stack overflow)
```

### After lwIP integration:
```
[ ] ping <device> works from PC
[ ] ARP requests answered correctly
[ ] DHCP obtains IP (if enabled)
[ ] TCP port 80 responds (if web server enabled)
```

### After EtherNet/IP stack:
```
[ ] EtherNet/IP scanner discovers device
[ ] Device sends identity capabilities
[ ] CIP class/instance queries work
[ ] Assembly instance data accessible
```

### After device profile:
```
[ ] I/O assembly data matches real I/O
[ ] Configuration changes persist
[ ] Reset service works
[ ] Web server status page shows device
```

---

## Conclusion

✅ **The good news:**
- 80% of the code is portable
- Core EtherNet/IP stack requires minimal changes
- Device profiles work unchanged
- Application logic is completely portable

❌ **The work needed:**
- Create TM4C Ethernet MAC driver (~1-2 weeks)
- Create lwIP netif adapter (~3-5 days)
- Adapt hardware initialization (~1 week)
- Test and debug (~2-3 weeks)

**Total effort: 2-3 months for experienced embedded engineer, 3-4 months for learning curve.**

