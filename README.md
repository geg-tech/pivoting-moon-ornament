# pivoting-moon-ornament
an ornament with a free-spinning light up PCB in the center. made for [hack club advent (day 10)!](https://advent.hackclub.com/) <br/>

![picture](https://github.com/geg-tech/pivoting-moon-ornament/blob/main/images%20n%20assets/screenie.png?raw=true) <br/>

this ornament is made up of a 3d printed "frame", two free-spinning mounts, and a light up PCB that contains a cd4017 + SN4700N + 555 timer circuit!
* watch the lights move around the moon and flash n stuff... wow....... <br/>

this project is a merge between day 1 and day 6 of hack club advent, combining the 3d printed snowflake ornament idea and a pcb LED ornament. i was mainly inspired by my mechanism during day 1 and using a print in place mechanism to make the snowflake in the center spin in the ornament, which led to me making this idea of a spinning center
* also partially inspired by those weird spinning keychains with pennies you see at gas stations

the circuit is a combination of a CD4017 chaser circuit and an inverter circuit (using a nand gate because style points!!!) i wanted to do something more unique with my pcb, while also not going into microcontrollers, which led to me picking logic gates as my other addition to this project. the 555 timer is also not adjustable!!! i used digikey's handy 555 timer calculator to figure out my desired timing and fixed it in place with my capacitor and resistor values

## CAD
![exploded view!! oh no!!](https://github.com/geg-tech/pivoting-moon-ornament/blob/main/images%20n%20assets/3d%20cad%20exploded.png?raw=true)
![the same pic as tje first one, the cad view](https://github.com/geg-tech/pivoting-moon-ornament/blob/main/images%20n%20assets/screenie.png?raw=true)
## Schematic
![pcb schematic](https://github.com/geg-tech/pivoting-moon-ornament/blob/main/images%20n%20assets/schem.png?raw=true)
## PCB
![pcb editor view](https://github.com/geg-tech/pivoting-moon-ornament/blob/main/images%20n%20assets/pcb.png?raw=true)
## 3D Views (pcb)
![front view](https://github.com/geg-tech/pivoting-moon-ornament/blob/main/images%20n%20assets/3d%20front.png?raw=true)
![back view](https://github.com/geg-tech/pivoting-moon-ornament/blob/main/images%20n%20assets/3d%20back.png?raw=true)
## BOM
* the parts BOM can be found in the production folder under bom.csv!
* but heres a simplified bom and estimated cost just in case :>
<br/>
* $7.30 for the pcb alone ($3.30 for standard global shipping, $4.00 for pcb) <br/>

| name                     | price per  | amount |
| :----------------------- | :--------: | -----: |
| coin battery cell holder |   $0.48    |      2 |
| 1uf capacitor            |   $1.49    |      1 |
| 50uf polarized capacitor |   $0.39    |      1 |
| 1206 yellow LEDs         |   $0.02    |     16 |
| 1k resistor              |   $0.10    |      1 |
| 50k resistor             |   $0.10    |      1 |
| 220 resistor             |   $0.10    |      2 |
| 555 timer                |   $0.31    |      1 |
| cd4017 IC                |   $1.39    |      1 |
| Quad Nand Gate IC        |   $2.86    |      1 |
| ornament shell 1         | 3d printed |      1 |
| ornament shell 2         | 3d printed |      1 |
| spinning pcb mount       | 3d printed |      2 |
| PCB                      |   $7.30    |      1 |

