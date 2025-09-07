# LOW POWER UART IP REQUIREMENTS QUESTIONNAIRE

## 1. Functional Requirements
**Primary Function:** Low Power UART with programmable baud rate and frame format
**Detailed Description:** UART with APB interface and parameterized receive/transmit FIFOs

**Key Features Required:**
- [ ] Programmable baud rate: _______________
- [ ] Configurable frame format (data bits, parity, stop bits): _______________
- [ ] APB interface: _______________
- [ ] Parameterized TX FIFO depth: _______________
- [ ] Parameterized RX FIFO depth: _______________
- [ ] Low power features: _______________
- [ ] Interrupt support: _______________
- [ ] Other features: _______________

## 2. Technical Specifications
**Target Technology:** [ ] FPGA [ ] ASIC [X] Generic
**Clock Frequency:** _____ MHz
**Interface Type:** [X] APB [ ] AHB [ ] AXI [ ] Custom: _____
**Data Width:** _____ bits (typically 32-bit for APB)
**FIFO Depths:** TX: _____ entries, RX: _____ entries

## 3. Existing IP Consideration
**CF_UART Analysis:**
The pre-installed CF_UART IP already provides:
- Configurable frame format (5-9 data bits, parity options, 1-2 stop bits)
- Programmable baud rate via 16-bit prescaler
- 16-byte TX and RX FIFOs (fixed depth)
- APB, AHBL, and Wishbone wrappers available
- 10 interrupt sources
- Low power clock gating feature
- Glitch filter and loopback capabilities

**Decision Required:**
- [ ] Use existing CF_UART IP (recommended - already verified and optimized)
- [ ] Create new custom UART IP
- [ ] Modify/extend existing CF_UART IP

**If using existing CF_UART:**
- [ ] Use as-is with APB wrapper
- [ ] Need different FIFO depths (current is 16 entries each)
- [ ] Need additional low power features
- [ ] Need different interface requirements

**If creating new UART:**
**Reason for new implementation:** _______________
**Specific requirements not met by CF_UART:** _______________

## 4. Low Power Requirements
**Power Optimization Features Needed:**
- [ ] Clock gating (already in CF_UART)
- [ ] Power domains
- [ ] Dynamic voltage/frequency scaling support
- [ ] Sleep/wake modes
- [ ] Reduced activity during idle
- [ ] Other: _______________

## 5. FIFO Requirements
**TX FIFO:**
- Depth: _____ entries (CF_UART has 16)
- Width: _____ bits per entry
- Threshold levels: _____

**RX FIFO:**
- Depth: _____ entries (CF_UART has 16)  
- Width: _____ bits per entry
- Threshold levels: _____

**FIFO Features:**
- [ ] Programmable thresholds (already in CF_UART)
- [ ] FIFO flush capability (already in CF_UART)
- [ ] FIFO level indicators (already in CF_UART)
- [ ] Other: _______________

## 6. APB Interface Requirements
**APB Version:** [ ] APB3 [ ] APB4 [ ] APB5
**Address Width:** _____ bits
**Data Width:** _____ bits (typically 32)
**Special Requirements:** _______________

## 7. Verification Requirements
**Coverage Target:** _____%
**Number of Sprints:** _____ (recommended: 3-4)
**Priority:** [ ] Performance [ ] Area [X] Power [ ] Features

## 8. Integration Requirements
**System Integration:**
- Target SoC: _______________
- Other peripherals to interface with: _______________
- Special timing requirements: _______________

## 9. Additional Requirements
**Special Features:**
- [ ] DMA support
- [ ] Multi-channel UART
- [ ] Hardware flow control (RTS/CTS)
- [ ] RS-485 support
- [ ] Other: _______________

---

## RECOMMENDATION BASED ON ANALYSIS:

The existing **CF_UART IP** appears to meet most of your requirements:
✅ Programmable baud rate (16-bit prescaler)
✅ Configurable frame format (5-9 data bits, parity, stop bits)
✅ APB interface wrapper available
✅ TX/RX FIFOs (16 entries each)
✅ Low power clock gating
✅ Comprehensive interrupt support
✅ Already verified and optimized

**Suggested Approach:**
1. **Sprint 1:** Integrate existing CF_UART with APB wrapper
2. **Sprint 2:** Add any missing low power features
3. **Sprint 3:** Customize FIFO depths if needed
4. **Sprint 4:** System integration and optimization

Please fill out all sections above and let me know your preferences!