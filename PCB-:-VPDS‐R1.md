# Vehicle Power Distribution System - Revision 1.

**Designed by Phuc Doan.**

**Tag: [VPDS-R1](https://github.com/RockSat-X/RSXVT2026/releases/tag/VPDS-R1).**

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e9f5b8de-6778-4580-8336-ba2e1814cb0f" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d84d10f1-1693-44d3-94d1-df6fac7226fe" width="600px"></kbd></p>&nbsp;

> [!IMPORTANT]
> This PCB has yet to be ordered, assembled, and evaluated completely.
> More erratas are to be expected, and documentation will be written to compensate for these issues.


---

# Erratas.

> [!CAUTION]
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/a0f337e9-131d-47f7-b7dd-ef0d14dc7b15" width="600px"></kbd></p>&nbsp;
>
> The series resistor and pull-up resistor for the UART line of the TMC2209s are too large.
> The series resistor `R3` should be abut 100 ohms and the pull-up resistor `R16` be about 1000 ohms.
> These values will allow UART communication to work properly at +3.3V logic.

> [!CAUTION]
>
> The ribbon I/O connector for this revision (`FFC2B28-24-G`) worked, but is not very mechanically strong.
> The cable can be inserted and locked into place, but the depth of insertion is not very deep.
> Furthermore, the locking mechanism is made of a small piece of plastic, which I myself broke.
>
> For future revisions, a larger ribbon connector should be used.

> [!CAUTION]
>
> This revision has the ribbon connector awfully close the battery connector,
> which makes latching and unlatching the connector difficult.
> The next revision should account for this.

> [!CAUTION]
>
> For proper operation, the `VREF` solder pad should be connected to +3.3V so that the TMC2209 ICs operate properly.
>
> For future revisions, `VREF` should be tied to +3.3V with a pull-up resistor rather than be left floating.












# Mechanical.

The PCB is 7cm x 7cm with four M3 mounting holes and is meant to be mounted on one of the sides of the CONSat near the batteries.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d841c007-553e-4a2d-860f-ce9853180d66" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b134a975-d8bd-47b8-8a5a-44dfa0e5ebf5" width="600px"></kbd></p>&nbsp;









# Stepper Motor Connectors.

> [!WARNING]
> Pin 1 of the 4-pinned connector is on the right.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ecea98e8-e45f-4842-b791-25a312a90554" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/5b7f34d5-19a1-44d3-8b3e-b3a42fa14d42" width="600px"></kbd></p>&nbsp;






# Voltage Connector.

> [!WARNING]
> Pin 1 of the 4-pinned connector is on the right.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/414e4e96-51d1-4c35-adbe-42018dbb2c34" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/54278785-35a0-4865-86f8-7275f40da223" width="600px"></kbd></p>&nbsp;

The voltage connector allows access to +3.3V and +5V if needed, but most important of these is the external power supply given by the vehicle interface.








# Battery Connectors.

> [!CAUTION]
> The negative (-) ( :black_circle: ) terminal of the battery should be connected to the _**LEFT**_ pin and the positive (+) ( :red_circle: ) be connected to the _**RIGHT**_ pin of the 2-pin connector. Reversing the connection will result in a negative voltage polarity!

> [!TIP]
> For future revisions, the PCB should have silkscreen clearly denoting the polarity of the connectors.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/16c5cf73-9984-46c2-8750-c7f6122adf69" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fd9aa8e0-87cb-4681-9812-4c6319deaf45" width="600px"></kbd></p>&nbsp;







# I/O Connector.

The I/O connector is to provide power and data lines to/from the `VehicleFlightComputer`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fe6907e3-f7bd-4ee0-9a2d-8b5b54be0b5f" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9bafc4f5-9c44-4229-ab54-6a480bf1530d" width="600px"></kbd></p>&nbsp;






# Electrical Inhibits.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1603c5d7-4747-4a11-a8e7-9473023674c2" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ddb403fe-e915-442f-9efa-0c0a6aae0cfa" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/240ca413-d676-4163-b13a-889037fa1aaa" width="600px"></kbd></p>&nbsp;

The electrical inhibits are designed so that when the pins are shorted, the corresponding component will be disabled.





# Test Points and Solder Bridges.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/607c8dae-f143-4f86-9dbb-4c6c12e66499" width="600px"></kbd></p>&nbsp;

- `VREF` (blue) : The `VREF` pin of the TMC2209 ICs; can be left floating, but for debugging purposes, can be soldered to and set to a specific voltage value.

- `MS1` / `MS2` (red) : The `MS1/AD0` and `MS2/AD1` pins per TMC2209 ICs. Because a single UART data line is shared between all three TMC2209s, each IC should have a different `MS1`/`MS2` configuration to ensure each have a unique address.

- `UART` (green) : Solder pad for inspecting the UART data line.

- `DIAG` (orange) : Solder pad for inspecting the `DIAG` pin per TMC2209 IC.

- `SPREAD` (yellow) : Can be left floating, but if needed, can be shorted to activate the `SPREAD` pin of the TMC2209 ICs.

- `GND` (purple) : When the `VehiclePowerDistributionSystem` PCB is mounted to the CONSat, the chassis can be grounded when this solder jumper is shorted; this can improve noise characteristics, but sometimes, so this is why it's configurable here.






# LEDs.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d1db8d04-329a-4065-9dde-787aac926ddf" width="600px"></kbd></p>&nbsp;

- `EXTERNAL POWER` (pink) : Indicates if there's external power coming from the vehicle interface.

- `BATTERY ENABLED` (green) : Indicates if the battery load-switch is enabled (i.e. we're using battery power).

- `STEP-X`, `STEP-Y`, `STEP-Z` (blue) : Indicates when a step signal is sent to per TMC2209 ICs.