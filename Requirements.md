* [x] 1 x placeholder for Raspberry Pi Compute Module 4 and/or Raspberry Pi Compute Module 5
* [x] Video
  - [x] 1 x HDMI output
  - [x] 1 x CSI input
  - [x] 1 x DSI output
* [x] PCIe
  - [x] 1 x 1-lane PCIe Gen 2.0, M.2 B-Key slot
  - [x] 1 x Nano-SIM slot, side-inserting from board edge
* [x] Ethernet
  - [x] 1 x 100Mb Ethernet directly to CM4
* [x] USB
  - [x] 1 x 100Mb Ethernet via USB
  - [x] 1 x MicroSD slot via USB
  - [x] 5 x vertical USB Type-C (USB 2.0)
  - [x] ~1 x vertical USB Type-A (USB 2.0), internal~
  - [x] 2 x horizontal USB Type-A (stacked)
  - [ ] ~1 x USB UART debug port~
  - [x] 1 x USB Type-C for flashing OS to compute module's eMMC
* [x] IO
  - [x] 40-pin Raspberry Pi compatible GPIO header (I2C and UART need to be green connector
  - [x] 5 x NO Relays, 120V 10A rated
  - [x] 2 x NC Relays, 120V 10A rated
  - [x] 8-ch 10bit or more ADC, 0~5V range
  - [x] 1 x isolated RS485
  - [x] 4 x RGB LED
  - [x] 1 x buzzer
  - [x] 1 x general purpose button switch
* [x] Misc
  - [x] 1 x Zigbee module, ~via SMA antenna~ via U.FL antenna
  - [x] 1 x TPM security module (SLB9670V)
  - [x] 1 x I2C EEPROM (via 8-pin DIP socket)
  - [x] RTC controller and a coin-cell battery
  - [x] Fan controller chip
  - [x] CM Wi-Fi disabling jumper
  - [x] CM Bluetooth disabling jumper
  - [x] Reset button
* [x] Power supplies
  - [x] 5V 5A for CM5
  - [x] 5V 5A for USB peripherals and 40p GPIO connector.
  - [x] 3.3V 3A for M.2 card
* [x] Power sources
  - [x] 1 x AC 120V power supply input, screw terminal
  - [x] 1 x DC power supply input, screw terminal
  - [x] 1 x Lithium battery for on-board UPS for 15 minutes run


## Tech Debts

* [x] check if correct I2C buses are used for CSI and DSI
* [x] check standoff heights for M.2
* [x] instead of using current-limiter IC, will 500mA SMD resettable fuses are enough for each USB downstream ports?
* [x] Zigbee module power gate
* [x] ADC input voltage divider
* [ ] check SIM card connection to M.2, with power supply capacity
* [ ] check if Green/Yellow LED swapped on USB 100M Ethernet
  - RTL8152 has not clear explanation for default LED settings.
* [x] GPIO VCC voltage 5V/3.3V selector (jumper or soft-controlled switch)
* [ ] USB CC pin for CM5
  - USB C is not powering the board. The board is only powered by power supply or battery. Thus, USB CC pins are not connected.
