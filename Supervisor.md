The Supervisor print is able to measure and balance a battery stack of 12 cells. Up to 16 Supervisor prints can be further stacked and interconnected via an isolated SPI bus allowing a total stack size of up to 192 cells. Each cell in this stack can be measured with an accuracy of 1.5mV within 13ms. Beside cell voltage the Supervisor hardware also monitors cell temperature.
![Supervisor image](https://github.com/hb9xcg/energex/blob/master/supervisor/doc/supervisor.jpeg)

### SPI Interface
| Pin           | Function      |
| ------------- |:-------------:|
| 1             | SDI           |
| 2             | 5V power      |
| 3             | CS            |
| 4 | GND |
| 5 | 5V Speisung |
| 6 | GND |
| 7 | Clock |
| 8 | GND |
| 9 | SDO |
| 10 | GND |

### Schematics
Schematcis and PCB can be downloaded as [Eagle documents](https://github.com/hb9xcg/energex/tree/master/supervisor/eagle).
