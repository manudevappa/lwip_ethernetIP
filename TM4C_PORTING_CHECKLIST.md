# TM4C Porting Checklist & Quick Reference

## Quick Answer: What's Hardware-Dependent?

### 🔴 MUST REWRITE (100% Hardware Specific)
```
EI_API_ADP_pruicssInit()        → TM4C Ethernet MAC init
EI_API_ADP_pruicssStart()       → Start MAC/lwIP 
DRV_PRUICSS_getCfgParams()      → Get TM4C Ethernet config
```

### 🟡 MUST ADAPT (50% Portable)
```
lwIP network interface         → Create TM4C netif driver
MAC address retrieval          → Read from TM4C EEPROM/ROM
PHY initialization            → Use standard MII/RMII driver
Task scheduling               → May work with FreeRTOS as-is
```

### 🟢 REUSE AS-IS (100% Portable)
```
Device profiles               ✅ (Generic & Discrete I/O)
CIP protocol layer           ✅ (EI_API_CIP_*)
EtherNet/IP adapter logic    ✅ (EI_API_ADP_init/run)
Configuration management     ✅
Web server service           ✅
Most application code        ✅
```

---

## Hardware Binding Points - Function Map

| Function | Location | Purpose | Status | TM4C Action |
|----------|----------|---------|--------|------------|
| `EI_API_ADP_pruicssInit()` | app_task.c:573 | Init PRU-ICSS + firmware | ❌ Not compatible | **REWRITE** with TM4C MAC init |
| `EI_API_ADP_pruicssStart()` | app_task.c:575 | Start PRU processor | ❌ Not applicable | **REPLACE** with lwIP start |
| `DRV_PRUICSS_getCfgParams()` | app_task.c:562 | Get PRU config | ❌ Not applicable | **REPLACE** with TM4C config getter |
| `DRV_BOARD_getMac()` | app_task.c:610 | Read MAC address | ⚠️ Board-specific | **ADAPT** to TM4C board |
| `EI_API_ADP_init()` | app_task.c:333 | Configure adapter | ✅ Portable | **USE AS-IS** |
| `EI_API_ADP_run()` | app_task.c:359 | Main stack loop | ✅ Portable | **USE AS-IS** |
| `EI_API_ADP_new()` | app_task.c:260 | Create adapter | ✅ Portable | **USE AS-IS** |
| `EI_API_CIP_NODE_new()` | app_task.c:312 | Create CIP node | ✅ Portable | **USE AS-IS** |
| `HWAL_init()` | app.c:139 | HAL init | ⚠️ Depends on HWAL impl | **CHECK** compatibility |
| `DEVICE_PROFILE_INTF_init()` | app_task.c:421 | Device profiles | ✅ Portable | **USE AS-IS** |

---

## AM64x → TM4C: Architecture Comparison

```
┌─ AM64x ─────────────────────────┐
│  Dual Core (R5F + DSP)          │
│  PRU-ICSS (2x PRU cores)         │
│  Dedicated real-time Ethernet   │
│  IEP Clock for PTP              │
│  PRU Firmware Required          │
│  Industrial Grade Performance   │
└─────────────────────────────────┘

┌─ TM4C ──────────────────────────┐
│  Single Core (Cortex-M4)        │
│  NO PRU equivalent              │
│  Standard Ethernet MAC (EMAC)   │
│  SysTick for timing             │
│  No firmware loading needed     │
│  Commercial Grade Performance   │
└─────────────────────────────────┘
```

### Key Differences:
1. **No real-time unit** → Must handle timing in Cortex-M4
2. **Single core** → I/O and protocol share CPU
3. **Standard Ethernet** → Use lwIP directly
4. **No PRU firmware** → lwIP stack is the "firmware"
5. **Lower performance** → May need optimization

---

## Files You Need to Create/Modify

### 📝 NEW FILES (Create in `src/tm4c/` or similar):

```
tm4c/
├── hal/
│   ├── tm4c_eth_mac.h          /* Ethernet MAC driver interface */
│   ├── tm4c_eth_mac.c          /* MAC init, RX/TX, interrupts */
│   ├── tm4c_eth_phy.h          /* PHY driver interface */
│   └── tm4c_eth_phy.c          /* PHY init, link status */
├── drivers/
│   ├── tm4c_board.h            /* Board utilities */
│   ├── tm4c_board.c            /* MAC addr, GPIO, UART */
│   ├── tm4c_eeprom.h           /* EEPROM driver (if needed) */
│   └── tm4c_eeprom.c
├── osal/
│   ├── tm4c_osal.h             /* OS abstraction (check if portable) */
│   └── tm4c_osal.c
├── config/
│   ├── tm4c_hwconfig.h         /* TM4C-specific hardware config */
│   └── tm4c_netif.c            /* lwIP network interface adapter */
└── app/
    ├── tm4c_app_task.c         /* Replace AM64x-specific code */
    └── tm4c_main.c             /* Entry point for TM4C */
```

### 🔧 MODIFY EXISTING FILES:

**`app_task.c`** - Biggest changes:
```c
// Current (AM64x):
static void EI_APP_TASK_stackInit(APP_SParams_t* pParam)
{
    EIP_SLoadParameter tParam;
    // ... fill PRU firmware pointers ...
    EI_API_ADP_pruicssInit(&tParam);
    EI_API_ADP_pruicssStart();
}

// New (TM4C):
#ifdef TM4C
static void EI_APP_TASK_stackInit(APP_SParams_t* pParam)
{
    TM4C_HW_Config hwCfg;
    hwCfg.macAddress = /* get from board */;
    hwCfg.phyAddr = TM4C_PHY_ADDRESS;
    TM4C_Eth_Init(&hwCfg);
    // lwIP already running, no additional start needed
}
#endif
```

**`app.c`** - Add conditionals:
```c
#ifdef AM64X
    #include "drivers/drivers.h"
    #include "custom/cust_drivers.h"
#elif TM4C
    #include "tm4c/tm4c_drivers.h"
    #include "tm4c/tm4c_board.h"
#endif
```

**`app.h`** - Add TM4C parameters:
```c
#ifdef TM4C
typedef struct {
    uint32_t tm4c_eth_base;
    uint32_t tm4c_phy_addr;
    // ...
} APP_STm4cAdapter_t;
#endif
```

**`config/cfg_example.h`** - Add TM4C board selection:
```c
#define CFG_BOARD_TYPE_TM4C_LAUNCHPAD    1
// or
#define CFG_BOARD_TYPE_TM4C_DEVELOPMENT  1
```

---

## Key Implementation Details

### 1. Ethernet MAC Driver Structure (Pseudo-code)

```c
/* tm4c/hal/tm4c_eth_mac.c */

typedef struct {
    uint32_t base;              // EMAC base address
    uint32_t desc_rx;           // RX descriptor pointer
    uint32_t desc_tx;           // TX descriptor pointer
    uint8_t mac_addr[6];        // MAC address
} TM4C_ETH_MAC_Obj;

uint32_t TM4C_Eth_MAC_init(TM4C_ETH_MAC_Obj* obj)
{
    // 1. Enable EMAC clock
    // 2. Configure DMA descriptors
    // 3. Set MAC address in hardware
    // 4. Enable interrupts
    // 5. Return handle
    return 0;
}

void TM4C_Eth_MAC_send(TM4C_ETH_MAC_Obj* obj, uint8_t* pkt, uint32_t len)
{
    // 1. Get TX descriptor
    // 2. Set buffer pointer and length
    // 3. Update EMAC register to transmit
    // 4. Update descriptor ownership
}

uint8_t* TM4C_Eth_MAC_recv(TM4C_ETH_MAC_Obj* obj, uint32_t* plen)
{
    // 1. Check RX descriptor status
    // 2. Return packet buffer if available
    // 3. Update buffer ownership
    // 4. Return NULL if no packet
}
```

### 2. lwIP Network Interface (Pseudo-code)

```c
/* tm4c/config/tm4c_netif.c */

static err_t tm4c_netif_init(struct netif *netif)
{
    netif->linkoutput = tm4c_netif_output;
    netif->output = etharp_output;
    netif->mtu = 1500;
    netif->hwaddr_len = ETHARP_HWADDR_LEN;
    // Copy MAC address to netif
    memcpy(netif->hwaddr, tm4c_mac_address, 6);
    return ERR_OK;
}

static err_t tm4c_netif_output(struct netif *netif, struct pbuf *p)
{
    // 1. Get packet from pbuf
    // 2. Call MAC send function
    return ERR_OK;
}

// In RX ISR or task:
static void tm4c_netif_recv_task(void)
{
    struct pbuf *p = pbuf_alloc(PBUF_RAW, packet_len, PBUF_POOL);
    // 1. Get packet from MAC
    // 2. Put data into pbuf
    // 3. Call netif->input(p, netif)
}

// In main init:
err_t tm4c_netif_add(struct netif *netif)
{
    netif_add(netif, &ipaddr, &netmask, &gw, 
              NULL, tm4c_netif_init, tcpip_input);
    return ERR_OK;
}
```

### 3. MAC Address Retrieval

**Option A: Hardcoded (Simplest)**
```c
static uint8_t tm4c_mac_address[] = {0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF};
```

**Option B: From EEPROM**
```c
void TM4C_Board_getMacAddr(uint8_t* pAddr)
{
    // Read from I2C EEPROM at offset 0
    EEPROM_read(0, pAddr, 6);
}
```

**Option C: From ROM**
```c
void TM4C_Board_getMacAddr(uint8_t* pAddr)
{
    // TM4C has user info ROM - check datasheet
    memcpy(pAddr, (void*)USER_INFO_ROM_ADDR, 6);
}
```

---

## Integration Checklist

### Phase 1: Foundation (Week 1-2)
- [ ] Create TM4C project structure
- [ ] Set up TivaWare SDK integration
- [ ] Verify FreeRTOS compatibility
- [ ] Create basic GPIO/UART drivers

### Phase 2: Ethernet Hardware (Week 3-5)
- [ ] Implement TM4C EMAC driver
- [ ] Implement MII/RMII PHY driver
- [ ] Test MAC loopback
- [ ] Test PHY link detection

### Phase 3: lwIP Integration (Week 6-7)
- [ ] Create lwIP netif adapter
- [ ] Connect MAC RX/TX to lwIP
- [ ] Test ARP requests
- [ ] Test ICMP ping (ping works = good sign!)

### Phase 4: EtherNet/IP Stack (Week 8-10)
- [ ] Replace stackInit for TM4C
- [ ] Test EtherNet/IP registration
- [ ] Test CIP capabilities discovery
- [ ] Test generic device profile

### Phase 5: Features & Optimization (Week 11-15)
- [ ] Test discrete I/O profile
- [ ] Web server functionality
- [ ] Performance tuning
- [ ] Real-world testing

---

## Common Pitfalls & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| **Ping doesn't work** | lwIP not properly initialized | Check netif_add() and netif_set_up() calls |
| **MAC address wrong** | Hardcoded/EEPROM retrieval failed | Print MAC during init, verify bytes |
| **Packet loss** | RX buffer overflow or ISR priority | Increase descriptor count, raise IRQ priority |
| **Slow performance** | Cortex-M4 overhead + lwIP overhead | Use DMA, optimize ISR, consider buffering |
| **EtherNet/IP doesn't register** | MAC/lwIP working but stack not initialized | Check EI_API_ADP_init() parameters |
| **Random crashes** | Memory corruption or stack overflow | Check task stack sizes, heap size |

---

## Minimal Test Program

Before integrating into full application:

```c
#include "tm4c/tm4c_eth_mac.h"
#include "tm4c/tm4c_eth_phy.h"
#include "lwip/init.h"
#include "lwip/netif.h"

int main(void)
{
    // 1. Initialize hardware
    TM4C_Eth_MAC_init();
    TM4C_Eth_PHY_init();
    
    // 2. Initialize lwIP
    lwip_init();
    
    // 3. Add network interface
    struct netif netif;
    tm4c_netif_add(&netif, &ip, &mask, &gw);
    
    // 4. Bring up interface
    netif_set_up(&netif);
    
    // 5. Loop
    while(1) {
        sys_check_timeouts();  // lwIP timeout handling
        sys_sem_signal(NULL);  // Allow ISRs
        
        // TODO: add EI_API_ADP_run() here after stack init
    }
}
```

If ping works → lwIP stack is ready for EtherNet/IP stack integration!

---

## Resources

1. **TM4C Datasheet** - Ethernet MAC section
2. **TivaWare User Guide** - Ethernet module
3. **lwIP Documentation** - Network interface creation
4. **EtherNet/IP Stack API** - Already in your code, read `EI_API.h`
5. **FreeRTOS Manual** - Task and ISR handling

---

## Success Criteria

✅ **MVP Complete When:**
1. ARP/ICMP ping works
2. EtherNet/IP registration succeeds
3. Generic device profile responds to CIP commands
4. Configuration can be changed and persisted
5. System runs for 1+ hour without crashes

✅ **Production Ready When:**
1. All features working (both profiles)
2. Web server functional
3. Robustness testing complete (1000+ connections)
4. Performance meets requirements
5. Documentation complete

