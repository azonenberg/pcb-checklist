# Schematic review checklist

## General

* [ ] CAD ERC 100% clean. If some errors are invalid due to toolchain quirks, each exception must be inspected and signed
off as invalid.
* [ ] Verify pin numbers of all schematic symbols against datasheet or external interface specification document (if not yet board proven).
* [ ] Schematic symbol matches chosen component package
* [ ] Thermal pads are connected to correct power rail (may not always be ground)
* [ ] Debug interfaces are not power gated in sleep mode
* [ ] Verify pinning of all cables to other boards in the system (straight through vs mirror)
* [ ] Verify that all IEEE-1149.1 (JTAG) compliant devices have their "Compliance Enable" pins hardwired or pulled to the correct state to unlock boundary scan features.

## Passive components

* [ ] Power/voltage/tolerance ratings specified as required
* [ ] Ceramic capacitors appropriately de-rated for C/V curve
* [ ] Polarized components specified in schematic if using electrolytic caps etc

## Power supply

### System power input

* [ ] Fusing and/or reverse voltage protection at system power inlet
* [ ] TVS at system power inlet
* [ ] Check total input capacitance and add inrush limiter if needed (NTC or soft-start load switches) to avoid damaging connectors or tripping upstream supplies.
* [ ] Specify a multi-stage differential and common-mode LC filter at the main DC power inlet to block internal switching noise from radiating out the power cable.

### Regulators

* [ ] Under/overvoltage protection configured correctly if used with voltage dividers chosen to tolerate maximum source tolerances.
* [ ] Verify estimated power usage per rail against regulator rating ensuring a minimum 20% continuous current headroom overhead.
* [ ] Current-sense resistors on power rails after regulator output caps, not in switching loop (SW, BOOT, PHASE).
* [ ] Remote sense used on low voltage or high current rails, routed as a differential pair terminating directly at the target processor pins.
* [ ] Linear regulators and voltage reference ICs are stable with selected output cap ESR across the entire operating temperature range.
* [ ] Confirm power rail sequencing against device datasheets, mapping POWER_GOOD logic flags to handle dependency rules.
* [ ] Ensure multi-rail ICs are protected against back-powering through internal ESD protection diodes when lower voltage rails activate first.

### Decoupling

* [ ] Decoupling present for all ICs, explicitly providing high-frequency ceramic caps at every individual VCC/GND pin pair.
* [ ] Decoupling meets/exceeds vendor recommendations if specified.
* [ ] Bulk decoupling present at PSU outputs using structural polymer or electrolytic capacitors.

### General

* [ ] All power inputs fed by correct voltage
* [ ] Check high-power discrete semiconductors and passives to confirm they can handle expected load
* [ ] Analog rails filtered/isolated from digital circuitry as needed

### Errata

* [ ] Read errata sheets (if available) for all major devices
* [ ] STM32: do not use JTRST pin as an I/O

## Signals

### Digital

* [ ] Signals are correct logic level for input pin
* [ ] Pullups on all open-drain outputs
* [ ] Pulldowns on all PECL outputs
* [ ] Termination on all high-speed signals to match required transmission line target impedances
* [ ] AC coupling caps on gigabit transceivers placed inline close to the source or receiver pins per standard specs.
* [ ] TX/RX paired correctly for UART, SPI, MGT, etc
* [ ] Differential pair polarity / pairing correct (Positive-to-Positive and Negative-to-Negative matched pin-for-pin).
* [ ] Active high/low enable signal polarity correct across all enable (EN), shutdown (SHDN), and reset (RST) inputs.
* [ ] I/O banking rules met on FPGAs etc, verifying correct rail voltages match the user I/O configuration constraints.
* [ ] When using auto-sensing level shifters, ensure the intended receiver doesn't have a pullup/down that overrides the internal edge accelerators.

### Analog

* [ ] RC time constant for attenuators sane given ADC sampling frequency to guarantee complete settling within the signal acquisition window.
* [ ] Verify frequency response of RF components across entire operating range. Don't assume a "1-100 MHz" amplifier has the same gain across the whole range.
* [ ] Verify polarity of op-amp feedback to prevent accidental positive feedback loops or latch-up.
* [ ] Isolate precision reference inputs for high-resolution ADCs (16-bit) using dedicated analog shielding pins.

### Clocks

* [ ] All oscillators meet required jitter / frequency tolerance. Be extra cautious with MEMS oscillators as these tend to have higher jitter under mechanical resonance.
* [ ] Correct load caps provided for discrete crystals calculated to match the exact crystal crystal load specification.
* [ ] Crystals only used if IC has an integrated crystal driver or active pierce oscillator circuit.
* [ ] Banking / clock capable input rules met for clocks going to FPGAs or MPUs (CC or GCLK pins only).
    * [ ] Xilinx FPGAs: single ended clocks use _P half of differential pairs.
    * [ ] If possible, create dummy design with all clocks and other key signals and verify it P&R's properly in the vendor IDE.

### Strap/init pins

* [ ] Pullup/pulldowns on all signals that need defined state at boot, ensuring they are never hard-wired to ground/VCC planes so automated testers can override them.
* [ ] Strap pins connected to correct rail for desired state, verified against the power sequencing timing windows.
* [ ] JTAG/ICSP connector provided for all programmable devices
* [ ] Config/boot flash provided for all FPGAs or MPUs without internal flash
* [ ] Reference resistors correct value and reference rail matching vendor specifications.

### External interface protection

* [ ] Power outputs (USB etc) current limited using self-resetting fuses (PTCs) or smart high-side power switches.
* [ ] ESD protection on data lines going off board using low-capacitance TVS arrays placed immediately at the connector interface

### Debugging / reworkability

* [ ] Use 0-ohm resistors vs direct hard-wiring for strap pins when possible to allow easy lab configuration isolation.
* [ ] Provide multiple ground clips/points for scope probes distributed evenly across the PCB space.
* [ ] Dedicated ground in close proximity to analog test points to minimize scope ground probe loops.
* [ ] Test points on all power rails
* [ ] Test points on interesting signals which may need probing for bringup/debug, including all primary clocks and reset networks
      
## Thermal

* [ ] Power estimates for all large / high power ICs under maximum peak operating configurations.
* [ ] Specify heatsinks, thermal interface materials (TIMs), and dedicated thermal copper pour parameters as needed directly on the schematic block notes

## Connectors/Interconnects:

* [ ] Verify every board to board and cable connector pinout against the mating board, cable drawing, and harness orientation. 
* [ ] Define which connector pins arepower, ground, shield/chasis, low-speed signal, high-speed signal, RF or reserved.
* [ ] Add sufficient ground pins adjacent to high speed, clock, reset, SPI, UART, and RF-adjacent signals
* [ ] Add ESD protection for all externally accessible signals close to the connector interface.
* [ ] Add current limiting or load switch protection for power outputs leaving the board. 

## Power sequencing/ Back-Power Protection:

* [ ] Verify all multi-rail IC sequencing requirements against datasheets.
* [ ] Confirm no I/O rail can back-power an unpowered core rail throigh internal ESD diodes
* [ ] Verify reset release timing relative to rail stability and clock availability.
* [ ] Confirm enable pins are never floating during power-up, brownout or reset.
* [ ] Add discharge paths if rails must collapse in a controlled sequence.

## Safety/Fault protection:

* [ ] Confirm overcurrent, overvoltage, reverse polarity, ESD, surge, and thermal protectionos are included where applicable.
* [ ] Verify protection devices are rated for worst case operating voltage/current/transient conditions. Confrim fuse/PTC/load-switch trip current does not nuisance-trip during inrush or peak load.
* [ ] Add fault telemetry where possible

## System level signals:

* [ ] Define reset hierarchy, system reset, processor reset, peripheral reset, sensor reset, radio reset. 
* [ ] Define interrupt polarity, pull state and wake behavior
* [ ] Add bus isolation or segmentation for I2C/SPI/CAN where one failed peripheral can lock the whole bus.
* [ ] Confirm shared buses have no address conflicts, voltage domain conflicts or missing pull ups.
* [ ] Confirm overcurrent, overvoltage, reverse polarity, ESD, surge, and thermal protectionos are included where applicable.
* [ ] Verify protection devices are rated for worst case operating voltage/current/transient conditions. Confrim fuse/PTC/load-switch trip current does not nuisance-trip during inrush or peak load.
* [ ] Add fault telemetry where possible



