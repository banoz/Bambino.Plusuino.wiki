Pressure sensor PWM output is connected to the flowmeter input.

_With 122.55 Hz PWM freq the timer divider needs to be 512, so 8 MHz timer clock divided by 512 brings 15,625 Hz timer firing which results in 127.5 samples per PWM period, 4/5 of which is 102 so the resolution is 12 bar / 102 = 0.12 bar, which is more than enough._

Pressure sensor BOM:

* 1/4G thread pressure transducer
* High-Pressure Nickel-Plated Brass Pipe Fitting, Bushing Reducing Adapter, 1/4 Male x 1/8 Female BSPP (McMaster-Carr 9151K179)
* High-Pressure Nickel-Plated Brass Pipe Fitting, Straight Connector, 1/4 BSPP Female (McMaster-Carr 9151K194)
* Water- and Steam-Resistant Food-Grade EPDM O-Ring, 1/16 Fractional Width, Dash Number 010 (McMaster-Carr 9561K11)
* Connection (DeLonghi 5332188800)
* Tube Ptfe Di2-de4 L=150 2Bushes (DeLonghi 5513213501)
* Spring (DeLonghi 6132101300)
* O-ring D=3 (DeLonghi 5313217701)

Pics:

![Connection with reducing adapter](https://github.com/banoz/banoz.github.io/blob/main/repository/img/Bambino.Plusuino/wiki/Pressure-sensor/p1.png)
![Transducer mounted with the straight connector](https://github.com/banoz/banoz.github.io/blob/main/repository/img/Bambino.Plusuino/wiki/Pressure-sensor/p3.png)
![PTFE tube inserted in connection](https://github.com/banoz/banoz.github.io/blob/main/repository/img/Bambino.Plusuino/wiki/Pressure-sensor/p4.png)
![PTFE tube inserted in heater](https://github.com/banoz/banoz.github.io/blob/main/repository/img/Bambino.Plusuino/wiki/Pressure-sensor/p5.png)