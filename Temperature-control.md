# NTC

NTC 50kΩ @25°C, ß25/80=3976K _(from FT ad materials)_

NRNE5043975 seems similar

Let's use logarithmic model for NRNE5043975 curve [a=-29.66, b=136.62], makes a good fit on 80-100C

`float t = (-29.66) * log(r / 1000) + 136.62`

Measurements are based on 50K/2K divider -> 127mV on 25C

# Heater

Time (t) needed to get amount of heat (Q) using power (P)

$`t = \frac{Q}{P} `$ 

Amount of heat (Q) needed to change temperature (ΔT) of given amount (m) of water (c = 4184 J/kg°C)

$`Q = mc\Delta{T}`$ 

Combining the two getting the time to heat given amount of water to get the desired temperature change

$`t = m\frac{c}{P}\Delta{T}`$ 

Given the FTH-II power is 1600W we can find max flow (V) for 70°C (95°C - 25°C) ΔT

$`1 = \frac{V}{1}\frac{4184}{1600}70`$, $`V = 0.0546\frac{l}{s}`$ $`(5.46\frac{ml}{s})`$

