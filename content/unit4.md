---
unit: 4
title: Thermo-electric and Thermionic Conversion, Wind Energy
short: Thermo-electric & Wind
weight: Section B (d) and Q6 came from this unit in 2025-26; no 2-mark question was set from it
syllabus: Thermo-electrical and thermionic conversions: principle of working, performance and limitations. Wind Energy: wind power and its sources, site selection criterion, momentum theory, classification of rotors, concentrations and augments, wind characteristics; performance and limitations of energy conversion systems.
---

The **thermo-electric generator** with its Seebeck effect, performance and limitations was asked in **all 5 papers**: prepare it first. In wind energy, learn the conversion principle, site selection and the horizontal axis turbine; **concentrators and augmenters** appeared for the first time in 2025-26. The Betz derivation is the one proof worth knowing.

### S u4s-seebeck | u4.te | What is the Seebeck effect?
The **Seebeck effect** is the production of an **e.m.f. in a closed circuit of two different conductors when their two junctions are kept at different temperatures**.

V = α (T_h − T_c)

where α is the Seebeck coefficient (V/K). It is the principle of the **thermocouple** and the **thermo-electric generator**. For metals α is a few μV/K; for semiconductors such as Bi₂Te₃ it is about 200 μV/K.

### S u4s-peltier | u4.te | State the Peltier effect.
The **Peltier effect** is the reverse of the Seebeck effect: when **current passes through a junction of two different conductors, heat is absorbed or released at the junction**, depending on the direction of current.

Q = π I, where π = α T is the Peltier coefficient.

If one junction absorbs heat, the other releases it. It is used in **thermo-electric coolers**: portable refrigerators, CPU and laser cooling.

### S u4s-thermionic | u4.thermionic | State thermionic conversion.
**Thermionic conversion** is the direct conversion of heat into electricity by **emission of electrons from a hot metal surface**.

A hot cathode (emitter, about 1600–2000 K) gives off electrons, which cross a small gap to a cooler anode (collector, about 800–1000 K) and return through the load. Emission follows the **Richardson-Dushman equation**: J = A T² exp(−φ / kT). Caesium vapour in the gap reduces space charge. Efficiency is about 10–20%.

### S u4s-em | u4.te | What do you mean by electromagnetic energy?
**Electromagnetic energy** is energy carried by **oscillating electric and magnetic fields** that travel as waves at the speed of light (3 × 10⁸ m/s), even through vacuum. It is emitted in packets called photons, each of energy **E = hν = hc / λ**.

Forms: radio waves, microwaves, infrared, visible light, ultraviolet, X-rays and gamma rays. Sunlight is electromagnetic energy, which collectors turn into heat and solar cells turn into electricity.

### S u4s-cutin | u4.wind | Define cut-in speed, rated speed, cut-out speed and tip speed ratio.
- **Cut-in speed:** wind speed at which the turbine starts to deliver power, about 3–4 m/s.
- **Rated speed:** speed at which it reaches rated power, about 11–14 m/s.
- **Cut-out speed:** speed at which it is stopped for safety, about 25 m/s.
- **Tip speed ratio:** ratio of blade tip speed to wind speed, **λ = ωR / V**. For a modern 3-blade turbine it is about 6–8; for a multi-blade windmill about 1.

### S u4s-hawt | u4.rotors | Write a short note on HAWT and VAWT.
| HAWT | VAWT |
|---|---|
| Rotor axis parallel to the ground and wind | Rotor axis vertical |
| Must face the wind (yaw needed) | Accepts wind from any direction |
| Generator at tower top | Generator at ground level |
| Efficiency high (C_p about 0.4–0.5) | Lower (about 0.15–0.4) |
| Self-starting | Darrieus is usually not self-starting |
| Example: 3-blade propeller | Savonius, Darrieus |

### S u4s-rotors | u4.rotors | What are the different types of wind turbine rotors?
**Horizontal axis:** single-, two- and three-blade propeller; multi-blade (American) windmill; Dutch type; sail type. They may be upwind or downwind.

**Vertical axis:** Savonius (S-shaped, drag type), Darrieus (egg-beater, lift type), H-rotor or giromill, and cup type.

**By force used:** lift-type rotors run fast and are efficient; drag-type rotors run slowly but have high starting torque.

### S u4s-betz | u4.betz | State the Betz limit.
The **Betz limit** says that no wind turbine can convert more than **16/27 (59.3%)** of the kinetic energy of the wind into mechanical energy.

It occurs when the wind leaving the rotor has one-third of the incoming speed (V₂ = V₁/3), that is, axial interference factor a = 1/3. Extracting all the energy would mean stopping the air, which would block the flow. Real turbines reach C_p of about 0.40–0.50.

### S u4s-augment | u4.augment | What are concentrators and augmenters?
**Concentrators and augmenters** are fixed structures around or near a wind rotor that **increase the air speed or mass flow through it**, so that a smaller rotor gives more power.

- A **concentrator** (upstream funnel or nozzle) speeds up the air entering the rotor.
- An **augmenter** (diffuser or shroud, usually downstream) creates low pressure behind the rotor and draws in more air.

As P ∝ V³, even a small rise in speed gives a large rise in power.

### L u4-teg | u4.te | Explain the principle of thermo-electric conversion and the working of a thermo-electric generator, with performance and limitations.
**Thermo-electric conversion** is the direct conversion of heat to electricity in solid materials by the **Seebeck effect**: a temperature difference between two junctions of dissimilar materials produces a voltage **V = α (T_h − T_c)**.

```fig 600x280 | Thermo-electric generator (one p-n couple)
box h 130 20 280 34 hl | Heat source T_h
box m 160 54 220 14 bold |
box n 170 68 80 100 | n-type\n\ne⁻ ↓
box p 290 68 80 100 | p-type\n\nholes ↓
box m1 160 168 100 14 bold |
box m2 280 168 100 14 bold |
box c1 130 182 135 34 soft | Heat sink T_c
box c2 275 182 135 34 soft | Heat sink T_c
box l 235 236 70 32 | Load
poly 165,175 112,175 112,252 233,252 noarrow
poly 378,175 430,175 430,252 305,252
text 95 240 small | −
text 447 240 small | +
text 532 90 small | metal strips join
text 532 107 small | the legs in series
arrow 465,60 465,175
text 532 145 small | heat flow
```

#### Related effects
1. **Seebeck:** temperature difference → voltage (generator, thermocouple).
2. **Peltier:** current → heating or cooling at a junction, Q = πI.
3. **Thomson:** heat is absorbed or released along a single conductor that carries current and has a temperature gradient.
4. **Joule:** unavoidable I²R heating.

#### Construction and working
1. An **n-type and a p-type** semiconductor leg are joined by a metal strip at the hot end.
2. Heat at the hot junction gives charge carriers more energy, so they diffuse to the cold end.
3. Electrons collect at the cold end of the n-leg (−) and holes at that of the p-leg (+).
4. The voltage drives d.c. through the load.
5. One couple gives only a few hundredths of a volt, so **many couples** are joined electrically in series and thermally in parallel to form a module.

#### Performance
**Figure of merit:** Z = α² σ / k, where σ is electrical and k is thermal conductivity. Usually ZT is quoted; good materials have **ZT ≈ 1**.

η_max = [(T_h − T_c) / T_h] × [√(1 + ZT_m) − 1] / [√(1 + ZT_m) + T_c / T_h]

**Example:** T_h = 600 K, T_c = 300 K, ZT_m = 1: η = 0.5 × (1.414 − 1) / (1.414 + 0.5) = **10.8%**.

| Material | Temperature range |
|---|---|
| Bismuth telluride (Bi₂Te₃) | up to about 250 °C |
| Lead telluride (PbTe) | about 250–600 °C |
| Silicon-germanium (SiGe) | about 600–1000 °C |

#### Advantages
No moving parts, silent, reliable, compact, works with any heat source, low maintenance.

#### Limitations
1. Low efficiency, about 3–8% in practice.
2. Costly and scarce materials (tellurium).
3. Hard to keep a large temperature difference, as the legs conduct heat.
4. Low voltage d.c.; thermal stress at the junctions.

#### Applications
Space probes (radioisotope generators in Voyager and the Curiosity rover), waste heat from engines and furnaces, remote pipeline sensors, stove-powered fans.

**Conclusion:** the thermo-electric generator gives up efficiency for simplicity and reliability. It is ideal for small, remote or waste-heat power.

### L u4-tefactors | u4.te | What factors affect the performance of thermo-electric devices? Explain the role of the Seebeck effect in power generation.
The **Seebeck effect** supplies the driving voltage of every thermo-electric device: V = α ΔT. How much of the heat becomes useful power then depends on the material, the temperatures and the design.

```fig 600x230 | Conflicting demands on a thermo-electric material
box a 20 20 160 50 | High Seebeck\ncoefficient α
box s 20 90 160 50 | High electrical\nconductivity σ
box k 20 160 160 50 | Low thermal\nconductivity k
box z 260 80 140 70 hl | Figure of merit\nZ = α²σ / k
box e 470 80 110 70 | High\nefficiency
arrow a z
arrow s z
arrow k z
arrow z e
text 330 185 small muted | heavily doped semiconductors give the best balance
```

#### Role of the Seebeck effect
1. It converts a temperature difference directly into voltage.
2. The **sign of α** differs for n-type (negative) and p-type (positive) legs, so their voltages add.
3. Open-circuit voltage of N couples: V_oc = N (α_p − α_n) ΔT.
4. Maximum power is delivered when load resistance equals internal resistance: **P_max = V_oc² / (4 R_i)**.

**Example:** N = 100, α_p − α_n = 400 μV/K, ΔT = 150 K gives V_oc = 100 × 400 × 10⁻⁶ × 150 = **6 V**. With R_i = 3 Ω, P_max = 36 / 12 = **3 W**.

#### Factors affecting performance
| Factor | Effect |
|---|---|
| **Temperature difference** | Voltage ∝ ΔT, power ∝ ΔT² |
| **Seebeck coefficient** | Power ∝ α² |
| **Electrical conductivity** | Low σ gives more I²R loss |
| **Thermal conductivity** | High k lets heat leak through the legs |
| **Load matching** | Power falls if R_L differs from R_i |
| **Contact resistance** | Poor joints waste both heat and voltage |
| **Leg geometry** | Long legs keep ΔT but add resistance |
| **Heat exchangers** | A poor sink reduces the real ΔT at the junctions |
| **Operating temperature** | Each material has one best range |

#### Why semiconductors are used
- **Metals:** high σ, but high k and very small α.
- **Insulators:** low k, but almost no σ.
- **Doped semiconductors** (about 10¹⁹–10²⁰ carriers per cm³): the highest α²σ, with moderate k.

#### Ways to improve performance
1. **Nanostructuring** and heavy-atom alloys scatter heat-carrying lattice vibrations and lower k.
2. **Segmented legs** use different materials along the length, each in its best range.
3. **Cascaded modules** work in stages.
4. Better heat sinks, thin solder joints and vacuum or aerogel insulation.

#### Limitations
α, σ and k are linked, so improving one often harms another. This keeps ZT near 1 and efficiency below 10% in most devices.

**Conclusion:** a good device needs high Z, a large temperature difference, a matched load and good heat exchangers. All four matter equally in design.

### L u4-thermionic | u4.thermionic,u4.te | Explain the thermionic converter, and give the difference between thermo-electric and thermionic conversion.
A **thermionic converter** changes heat directly into electricity by **boiling electrons off a hot metal surface** (thermionic emission, or the Edison effect). The electrons act as the working fluid of a heat engine.

```fig 600x260 | Thermionic converter
box e 150 60 40 130 hl | E
box g 190 60 90 130 soft | caesium\nvapour\n(gap)\ne⁻ →
box c 280 60 40 130 | C
arrow 50,125 148,125 hl
text 95 110 small | heat in
arrow 320,125 420,125
text 372 110 small | heat out
text 165 45 small | emitter 1600–2000 K
text 325 45 small | collector 800–1000 K
box l 200 215 70 32 | Load
poly 300,190 300,231 272,231
poly 200,231 170,231 170,192
text 335 222 small | e⁻ return
text 510 100 small | V ≈ (φ_E − φ_C) / e
text 510 125 small | φ = work function
```

#### Working
1. Heat raises the **emitter** (tungsten, rhenium or molybdenum) to about 1600–2000 K.
2. Electrons with energy above the **work function φ_E** escape.
3. They cross a narrow gap (below about 1 mm) to the cooler **collector**, whose work function φ_C is lower.
4. The electrons return to the emitter through the load, giving d.c.
5. **Caesium vapour** supplies positive ions that cancel the **space charge** and also lower the work functions.

#### Performance
Current density by the Richardson-Dushman equation: **J = A T² exp(−φ / kT)**, with A ≈ 1.2 × 10⁶ A/m² K².

- Voltage per cell: about 0.5–1 V
- Power density: about 1–10 W/cm²
- Efficiency: about 10–20%

Output rises sharply with emitter temperature and falls with space charge, radiation loss and a wide gap.

#### Thermo-electric versus thermionic
| Basis | Thermo-electric | Thermionic |
|---|---|---|
| Principle | Seebeck effect in a solid | Electron emission from a hot surface |
| Path of electrons | Through semiconductor legs | Through vacuum or caesium gap |
| Hot-side temperature | about 400–1300 K | about 1600–2000 K |
| Materials | Bi₂Te₃, PbTe, SiGe | W, Re, Mo with Cs vapour |
| Efficiency | about 3–8% | about 10–20% |
| Main loss | Heat conduction in the legs | Radiation, space charge |
| Life, simplicity | Simple, very long life | Difficult sealing, shorter life |
| Use | Sensors, waste heat, space | Space reactors, topping units |

#### Advantages
High power density, no moving parts, high heat-rejection temperature, so it can **top** a steam cycle.

#### Limitations
Needs very high temperature, costly refractory metals, precise tiny gap, emitter evaporation, low voltage d.c. output.

**Conclusion:** both are direct converters without moving parts. Thermo-electric devices win at moderate temperature and in reliability, and thermionic converters win at very high temperature and in power density.

### L u4-wind | u4.wind | Explain the principle of wind energy conversion, the wind power sources, the main components of a windmill, and the methods to overcome fluctuating output.
**Wind** is air in motion caused by **unequal heating of the earth by the sun** and by the earth's rotation. A **wind energy conversion system (WECS)** turns the kinetic energy of wind into mechanical and then electrical energy.

```fig 600x290 | Main components of a horizontal axis wind turbine
box nac 230 60 270 80 | 
box hub 190 82 40 36 hl | Hub
box gb 265 78 75 44 soft | Gearbox
box gen 385 78 85 44 soft | Generator
line 230,100 265,100
line 340,100 385,100
box b1 203 10 14 72 bold |
box b2 203 118 14 72 bold |
text 160 30 small | rotor blade
text 365 45 small | nacelle
box tw 345 140 40 110 | 
text 415 200 small | tower
box yaw 335 140 60 12 bold |
text 435 160 small | yaw drive
box fd 300 250 130 22 soft | Foundation
arrow 40,70 150,70 hl
arrow 40,100 150,100 hl
arrow 40,130 150,130 hl
text 80 50 small | wind V
box tr 505 215 85 45 | Transformer\n→ grid
poly 385,235 505,235
```

#### Sources of wind
1. **Planetary winds:** hot air rises at the equator and flows towards the poles; trade winds and westerlies.
2. **Local winds:** land and sea breezes, mountain and valley winds.
3. **Seasonal winds:** the monsoon, the main source in India (May to September).

#### Principle
Mass flow ṁ = ρ A V, so the power in the wind is

**P = ½ ṁ V² = ½ ρ A V³**

Turbine output P_t = ½ ρ A V³ C_p, where C_p ≤ 0.593. Power varies with the **cube of wind speed** and the **square of the diameter**: doubling the speed gives eight times the power.

#### Components
| Part | Function |
|---|---|
| **Rotor (blades, hub)** | Captures energy by aerodynamic lift |
| **Pitch control** | Turns blades to limit power |
| **Gearbox** | Raises about 10–20 rpm to about 1000–1500 rpm |
| **Generator** | Induction or synchronous machine |
| **Yaw drive** | Turns the rotor into the wind |
| **Brake, controller** | Safety and automatic operation |
| **Tower** | Lifts the rotor to stronger wind |

#### Methods to overcome fluctuating output
1. **Storage:** batteries, pumped hydro, compressed air, flywheels, hydrogen.
2. **Grid connection** and spreading wind farms over a wide area.
3. **Hybrid systems:** wind-solar, wind-hydro, wind-diesel.
4. **Pitch control and variable-speed generators** (DFIG, or full converter).
5. **Wind forecasting** and demand management.

#### Importance and advantages
Free and clean, no water use, land below can be farmed, low running cost, quick to build.

#### Limitations
Variable, low energy density, noise, visual impact, high initial cost, suitable sites are often remote.

**Conclusion:** wind power depends most of all on wind speed. Storage, hybrid operation and power electronics smooth its fluctuations for grid use.

### L u4-site | u4.site,u4.wind | What are the site selection criteria for a wind energy conversion system, and the advantages of WECS?
**Site selection** decides the success of a wind farm because power varies as **V³**. A site with an average of 7 m/s has (7/6)³ = 1.59 times the energy flux of a similar site with 6 m/s.

```fig 600x250 | Wind flow over a hill and the best turbine location
path hl | M 20 200 C 150 200, 190 90, 270 85 S 400 200, 580 200
line 20,200 580,200 dash
arrow 20,150 120,140
arrow 20,110 130,95
arrow 20,70 160,48
arrow 180,45 370,45 hl
line 270,85 270,30
line 270,30 250,10
line 270,30 292,14
line 270,30 270,56
text 400 28 small | best: smooth hilltop, wind speeds up
text 465 130 small | turbulent wake: avoid
path dash | M 400 160 C 420 140, 440 180, 460 160 S 500 180, 520 160
text 75 225 small muted | open windward plain or sea
```

#### Site selection criteria
1. **High annual average wind speed:** preferably above about 6–7 m/s at hub height.
2. **Wind data:** at least one year of speed and direction records from a mast or LiDAR; study the wind rose and the speed-duration curve.
3. **Wind structure:** steady flow with little gust and turbulence.
4. **Altitude and height:** wind speed rises with height, V₂ / V₁ = (h₂ / h₁)^α, with α ≈ 1/7 on open land.
5. **Terrain:** open plains, coasts, smooth hilltops, mountain gaps, offshore. Avoid trees and buildings; keep a distance of about 10 or more times the obstacle height.
6. **Ground condition:** firm soil for foundations, low earthquake and cyclone risk.
7. **Nearness to grid and roads:** to carry long blades and lower the line cost.
8. **Land cost and availability.**
9. **Environment:** away from homes (noise, shadow flicker), airports, radar and bird routes.
10. **Climate:** little icing, salt spray, dust or lightning.

#### Spacing in a wind farm
Turbines are kept about **3–5 rotor diameters** apart across the wind and **5–9 diameters** along the wind, to limit wake loss.

#### Example of height effect
If V = 6 m/s at 10 m, then at 80 m: V = 6 × (80/10)^(1/7) = 6 × 1.346 = **8.08 m/s**, and the available power is 1.346³ = **2.44 times**.

#### Good sites in India
Muppandal (Tamil Nadu), Jaisalmer (Rajasthan), Kutch (Gujarat), Chitradurga (Karnataka), Satara (Maharashtra).

#### Advantages of WECS
| Advantage | Reason |
|---|---|
| No fuel cost | Wind is free |
| Clean | No emission or cooling water in operation |
| Dual land use | Farming and grazing continue |
| Modular | Built and expanded quickly |
| Remote supply | Works with batteries or diesel |

#### Limitations
Fluctuating output, noise, high capital cost, and distance from load centres.

**Conclusion:** the best site combines strong, steady wind with clear terrain, firm ground, and nearby roads and grid. Wind speed is the first test, and all others follow.

### L u4-betz | u4.betz | Using the Betz model (momentum theory), derive the power extracted from wind and the condition for maximum power.
**Momentum theory** treats the rotor as a thin **actuator disc** that slows the air passing through it. **Assumptions:** steady, incompressible, frictionless flow; uniform velocity over the disc; no rotation in the wake; pressure far upstream and downstream equal to atmospheric.

```fig 600x250 | Betz stream-tube model
path | M 40 80 C 200 78, 240 50, 300 45 S 420 15, 560 12
path | M 40 160 C 200 162, 240 190, 300 195 S 420 225, 560 228
box d 294 40 12 160 hl |
arrow 50,120 130,120 hl
arrow 320,120 385,120 hl
arrow 490,120 535,120 hl
text 90 105 small | V₁, A₁
text 353 105 small | V, A
text 512 105 small | V₂, A₂
text 300 225 small | rotor disc
text 90 185 small muted | upstream
text 500 195 small muted | downstream
```

#### Derivation
Let V₁, V and V₂ be the wind speeds upstream, at the rotor and downstream.

**1. Mass flow:** ṁ = ρ A V

**2. Force on the rotor** (change of momentum): F = ρ A V (V₁ − V₂)

**3. Power by force:** P = F V = ρ A V² (V₁ − V₂) … (i)

**4. Power by kinetic energy:** P = ½ ρ A V (V₁² − V₂²) … (ii)

**5. Equating (i) and (ii):** V = **(V₁ + V₂) / 2**

So the speed at the rotor is the mean of the upstream and downstream speeds.

**6. Put V in (ii):**

P = ¼ ρ A (V₁ + V₂)(V₁² − V₂²)

#### Condition for maximum power
Differentiate with respect to V₂ and equate to zero:

dP/dV₂ = 0 → 3V₂² + 2V₁V₂ − V₁² = 0 → (3V₂ − V₁)(V₂ + V₁) = 0

The practical solution is **V₂ = V₁ / 3**, and then V = 2V₁ / 3.

#### Maximum power
P_max = ¼ ρ A (4V₁/3)(8V₁²/9) = **(8/27) ρ A V₁³**

Power in the wind P₀ = ½ ρ A V₁³, so

**C_p,max = P_max / P₀ = 16/27 = 0.593**

This is the **Betz limit**.

#### In terms of the interference factor
Let a = (V₁ − V) / V₁. Then V₂ = V₁ (1 − 2a) and **C_p = 4a (1 − a)²**, which is maximum at a = 1/3.

| a | V₂ / V₁ | C_p |
|---|---|---|
| 0.1 | 0.8 | 0.324 |
| 0.2 | 0.6 | 0.512 |
| **1/3** | **1/3** | **0.593** |
| 0.5 | 0 | 0.500 |

#### Axial thrust
F = 2 ρ A V₁² a (1 − a). It is greatest at a = ½, where F = ½ ρ A V₁². The tower must withstand this force.

#### Why real turbines give less
Wake rotation, a finite number of blades, tip loss and blade drag limit C_p to about 0.40–0.50.

**Conclusion:** maximum power is obtained when the wind is slowed to one-third of its original speed. Even an ideal rotor can extract only 59.3% of the wind's energy.

### L u4-rotors | u4.rotors,u4.wind | Classify wind turbines and explain the working of a horizontal axis wind turbine with a neat sketch; compare it with vertical axis types.
Wind turbines are classified mainly by the direction of the **rotor axis**: **horizontal axis (HAWT)**, parallel to the wind, and **vertical axis (VAWT)**, perpendicular to the ground.

```fig 600x250 | Common wind rotors
circle h1 80 80 6 bold |
line 80,80 80,20
line 80,80 28,110
line 80,80 132,110
line 80,86 80,200
text 80 220 small | 3-blade HAWT
circle h2 215 80 40 |
line 215,40 215,120
line 175,80 255,80
line 187,52 243,108
line 187,108 243,52
line 215,120 215,200
text 215 220 small | multi-blade
line 355,35 355,200
path hl | M 355 60 A 28 28 0 0 1 355 130
path hl | M 355 50 A 28 28 0 0 0 355 120
text 355 220 small | Savonius
line 500,25 500,200
path hl | M 500 35 C 570 70, 570 140, 500 175
path hl | M 500 35 C 430 70, 430 140, 500 175
text 500 220 small | Darrieus
```

#### Classification
1. **By axis:** horizontal, vertical.
2. **By blades:** single, two, three, multi-blade.
3. **By force:** lift type (propeller, Darrieus), drag type (Savonius).
4. **By rotor position:** upwind, downwind.
5. **By speed:** constant speed, variable speed.
6. **By size:** small (up to about 100 kW), medium, large (above 1 MW).

#### Working of a HAWT
1. The yaw drive turns the rotor to face the wind.
2. Air moves faster over the curved side of the **aerofoil blade**, which creates low pressure and a **lift force**.
3. The part of the lift in the plane of rotation turns the rotor at about 10–20 rpm.
4. The gearbox raises the speed and the generator makes electricity.
5. Above rated speed, **pitch control** turns the blades to hold rated power; at about 25 m/s the turbine stops.

Three blades are preferred for balance, smooth torque, low noise and good efficiency.

```fig 460x200 | Power curve of a wind turbine
line 50,160 430,160
line 50,160 50,20
path hl | M 100 160 C 150 155, 180 60, 230 50 L 370 50 L 370 160
text 100 175 small | cut-in 3–4
text 230 175 small | rated 12
text 370 175 small | cut-out 25 m/s
text 300 38 small | rated power
```

#### Vertical axis turbines
- **Savonius:** two half-cylinders in S shape; drag type, slow, high starting torque, C_p about 0.15–0.2. Used for pumping.
- **Darrieus:** two or three curved blades; lift type, fast, C_p about 0.3–0.4, but needs a starting motor.

#### Comparison
| Basis | HAWT | VAWT |
|---|---|---|
| Wind direction | Needs yaw | Any direction |
| Generator | On top, hard to service | On ground, easy |
| Efficiency | High | Lower |
| Tower | Tall, costly | Short or guyed |
| Wind available | Strong, at height | Weak, near ground |
| Torque | Steady | Pulsating |
| Use | Power plants | Small, urban, pumping |

**Conclusion:** the three-blade upwind HAWT dominates power generation because of its efficiency and height. VAWTs stay useful for small systems in turbulent or shifting wind.

### L u4-augment | u4.augment | What are concentrators and augmenters? Explain their role in enhancing wind energy conversion and their limitations.
**Concentrators and augmenters** are devices that raise the **speed or mass flow** of air through a wind rotor. Since P = ½ ρ A V³ C_p, a small rise in V gives a large rise in power: 26% more speed doubles the power.

```fig 600x250 | (a) Concentrator upstream and (b) diffuser augmenter downstream
path hl | M 40 30 L 190 80 L 260 80
path hl | M 40 200 L 190 150 L 260 150
box r1 215 84 8 62 bold |
arrow 20,115 90,115
arrow 130,115 205,115 hl
text 150 215 small | (a) converging nozzle: speed rises
text 75 100 small | V
text 165 100 small | > V
path hl | M 350 80 L 400 80 L 550 30
path hl | M 350 150 L 400 150 L 550 200
box r2 380 84 8 62 bold |
arrow 310,115 370,115
arrow 400,115 540,115
text 450 215 small | (b) diffuser: low pressure behind
text 480 90 small | suction
text 300 238 small muted | rotor shown as a thick bar
```

#### Working principle
1. A **concentrator** is a converging funnel in front of the rotor. By continuity (A V = constant), air speeds up as the area falls.
2. A **diffuser augmenter** is a widening duct behind the rotor. It recovers pressure, so the pressure just behind the rotor falls below atmospheric and **more air is sucked through**.
3. With more mass flow, output per unit of **rotor area** can exceed the Betz value for a bare rotor. If the larger duct exit area is used in the calculation, no physical law is broken.

#### Types
| Type | How it works |
|---|---|
| **Converging nozzle or funnel** | Narrows and speeds up the flow |
| **Diffuser-augmented turbine (DAWT)** | Shroud with a diverging exit; the most studied type |
| **Shroud with brim ("wind lens")** | Flange creates vortices and low pressure |
| **Tip vanes (dynamic inducer)** | Small vanes on blade tips draw in extra air |
| **Vortex augmenter** | Delta wing makes strong vortices that drive small rotors |
| **Deflector or guide vanes** | Steer air to the driving side of a VAWT |
| **Natural concentrators** | Hills, mountain passes, gaps between buildings |

#### Role in wind energy conversion
1. **More power** from the same rotor: laboratory and field tests show about 1.5–4 times that of a bare rotor.
2. **Lower cut-in speed**, so weak-wind sites become useful.
3. **Smaller, faster rotor**, which simplifies the gearbox.
4. **Lower tip loss and noise**, as the shroud covers the blade tips.
5. Smoother flow for VAWTs in urban places.

#### Limitations
1. **Large, heavy structure**, costly for big turbines.
2. **High wind load** on the shroud and tower in storms.
3. The whole assembly must **yaw** to face the wind.
4. In an open flow, part of the air **spills around** a simple funnel, so the gain is less than ideal.
5. Flow separation in short, wide diffusers.
6. More maintenance, visual impact, transport problems.

**Example:** if a diffuser raises rotor wind speed by 30%, the power rises by 1.3³ = **2.2 times**.

**Conclusion:** augmenters improve small turbines in low-wind and urban sites. For large machines, a longer blade is cheaper than a shroud, so bare rotors remain standard.

### N u4-num | u4.betz,u4.wind | A wind turbine has a rotor of 80 m diameter in a 10 m/s wind. Find the available power, maximum power, actual output, thrust and rotor speed.
**Given / assumed:** D = 80 m, V = 10 m/s, air density ρ = 1.225 kg/m³, C_p = 0.40, combined gearbox and generator efficiency = 0.90, tip speed ratio λ = 7.

```fig 600x170 | Flow of power from wind to grid
box a 10 50 120 60 | Wind\n3.08 MW
box b 165 50 120 60 dash | Betz limit\n1.82 MW
box c 320 50 120 60 | Rotor (C_p 0.4)\n1.23 MW
box d 475 50 115 60 hl | Generator\n1.11 MW
arrow a b
arrow b c
arrow c d
```

#### Step 1: Swept area
A = π D² / 4 = 3.1416 × 80² / 4 = **5026.5 m²**

#### Step 2: Power available in the wind
P₀ = ½ ρ A V³ = 0.5 × 1.225 × 5026.5 × 10³ = 3.079 × 10⁶ W = **3.08 MW**

This is the kinetic energy that passes through the swept circle every second. The power density is ½ ρ V³ = 612.5 W/m².

#### Step 3: Maximum power by Betz
P_max = 0.593 × 3.079 = **1.82 MW**

This would occur if the wind left the rotor at V₂ = 10 / 3 = 3.33 m/s.

#### Step 4: Actual output
Rotor power = 0.40 × 3.079 = **1.23 MW**

Electrical output = 1.232 × 0.90 = **1.11 MW**

#### Step 5: Axial thrust at the Betz condition
F = 2 ρ A V² a (1 − a), with a = 1/3:

F = 2 × 1.225 × 5026.5 × 100 × (1/3)(2/3) = **273.7 kN**

The greatest possible value, at a = ½, is ½ ρ A V² = 307.9 kN. The tower and foundation are designed for such loads and for storm gusts.

#### Step 6: Rotor speed
Tip speed = λ V = 7 × 10 = 70 m/s

ω = 70 / 40 = 1.75 rad/s, so N = 60 ω / 2π = **16.7 rpm**

This is why a gearbox, or a many-pole direct-drive generator, is required.

#### Step 7: Effect of wind speed
| V (m/s) | P₀ (MW) | Electrical output (MW) |
|---|---|---|
| 5 | 0.385 | 0.139 |
| 8 | 1.576 | 0.567 |
| 10 | 3.079 | 1.108 |
| 12 | 5.320 | 1.915 |

The table assumes the same C_p at every speed. Going from 5 to 10 m/s raises the output eight times, which confirms the **cube law**. In practice, output is held at the rated value above rated speed.

**Conclusion:** the turbine delivers about 1.11 MW, which is 36% of the power in the wind. In the exam, write the formula, state the assumed density and C_p, and then substitute.
