---
unit: 2
title: Solar Thermal Energy
short: Solar Thermal Energy
weight: Section A (c, d), Section B (b) and Q4 came from this unit in 2025-26
syllabus: Solar Thermal Energy: solar radiation, flat plate collectors and their materials, applications and performance, focusing of collectors and their materials, applications and performance; solar thermal power plants, thermal energy storage for solar heating and cooling, limitations.
---

This unit is very predictable. **Solar radiation** (2 marks), the **flat plate collector** and **types of collectors** were asked in **all 5 papers**. The solar thermal plant and solar pond come from the 100-mark papers; **thermal storage** was asked in both of the last two papers, so do not skip it.

### S u2s-radiation | u2.radiation | What is solar radiation? State its benefits.
**Solar radiation** is the electromagnetic energy emitted by the sun, which behaves like a black body at about 5800 K. It reaches the earth as ultraviolet (about 7%), visible (about 47%) and infrared (about 46%) radiation.

At the ground it has two parts: **beam (direct)** and **diffuse (scattered)**; their sum is **global** radiation.

Benefits: free and clean source of heat and electricity, drives photosynthesis, wind and the water cycle, and is used for drying, cooking and water heating.

### S u2s-irradiance | u2.radiation | State solar irradiance and sun peak hours.
**Solar irradiance** is the solar **power** falling on unit area at an instant. Unit: **W/m²**. On a clear noon it is about 1000 W/m².

**Sun peak hours (peak sun hours)** is the number of hours per day for which irradiance of **1000 W/m²** would give the same energy as the actual day:

PSH = daily insolation (kWh/m²) / 1 kW/m²

Example: a place receiving 5.5 kWh/m² per day has 5.5 sun peak hours. The figure is used to size PV systems.

### S u2s-insolation | u2.radiation | Define solar insolation and the solar constant.
**Solar insolation** is the solar **energy** received on unit area over a given time (irradiance integrated over time). Unit: kWh/m² per day or MJ/m² per day. India receives about 4–7 kWh/m² per day.

**Solar constant (I_sc)** is the solar power received per unit area **perpendicular to the rays, outside the atmosphere, at the mean earth-sun distance**. Its standard value is **1367 W/m²** (recent measurements give about 1361 W/m²).

### S u2s-declination | u2.radiation | Calculate the angle of declination for 7 May of a leap year.
**Declination (δ)** is the angle between the sun-earth line and the earth's equatorial plane. Cooper's equation:

δ = 23.45 sin [360 (284 + n) / 365]

Day number in a leap year: n = 31 + 29 + 31 + 30 + 7 = **128**

δ = 23.45 sin [360 × 412 / 365] = 23.45 sin (406.36°) = 23.45 sin (46.36°) = 23.45 × 0.7236

**δ ≈ +16.97°** (north)

### S u2s-angles | u2.radiation | Define hour angle, zenith angle and tilt angle.
1. **Hour angle (ω):** angle through which the earth must turn to bring the local meridian under the sun; 15° per hour, zero at solar noon.
2. **Zenith angle (θ_z):** angle between the sun's rays and the vertical. Altitude angle = 90° − θ_z.
3. **Tilt angle (β):** angle between the collector and the horizontal. For year-round use it is kept about equal to the latitude.
4. **Angle of incidence (θ):** angle between the rays and the normal to the surface.

### S u2s-cr | u2.focusing | Define concentration ratio.
**Concentration ratio (C)** is the ratio of the **aperture area** that collects sunlight to the **absorber (receiver) area**:

C = A_aperture / A_absorber

- Flat plate collector: C = 1
- Parabolic trough: about 30–80
- Central receiver: about 300–1000
- Paraboloid dish: about 1000 or more

A higher ratio gives a higher temperature and smaller heat loss area, but needs more accurate sun tracking.

### S u2s-selective | u2.fpc | What is a selective coating?
A **selective coating** is a thin surface layer on the absorber plate that has **high absorptivity (α ≈ 0.9–0.95) for short-wave solar radiation** and **low emissivity (ε ≈ 0.1) for long-wave heat radiation**.

It absorbs most sunlight but radiates little heat, so plate temperature and efficiency rise. Examples: black chrome, black nickel, copper oxide and titanium-nitride-oxide coatings on copper or aluminium.

### S u2s-pondzones | u2.pond | What is a solar pond? Name its zones.
A **solar pond** is a pool of salt water that **collects and stores solar heat** at the bottom. A salt gradient stops hot water from rising.

Zones:
1. **Upper convective zone (UCZ):** thin, cool, almost fresh water.
2. **Non-convective zone (NCZ):** salinity rises with depth; acts as transparent insulation.
3. **Lower convective zone (LCZ):** hot, saturated brine at about 70–90 °C; stores the heat.

### S u2s-storage | u2.storage | Why is thermal energy storage needed? Name its types.
Solar energy is available only in daytime and varies with the weather, while heat is often needed at night. **Thermal energy storage** keeps surplus heat for later use, so supply matches demand and the plant runs longer.

Types:
1. **Sensible heat:** water, rocks, molten salt (Q = m c ΔT).
2. **Latent heat:** phase change materials such as paraffin, salt hydrates and ice (Q = m L).
3. **Thermochemical:** reversible chemical reactions.

### L u2-radiation | u2.radiation | Explain solar radiation, its components at the earth's surface and its measurement.
**Solar radiation** is the energy given out by the sun as electromagnetic waves. The sun's surface is near 5800 K, so most of the energy lies between 0.3 and 3 μm. Just outside the atmosphere the average value on a normal surface is the **solar constant, 1367 W/m²**.

```fig 600x250 | Components of solar radiation at the earth's surface
circle s 60 40 28 hl | Sun
ellipse c 300 75 90 28 soft | clouds, dust, gases
arrow 88,48 212,68
arrow 80,62 240,215 hl
text 128 160 small | beam (direct)
arrow 300,103 270,215 dash
arrow 340,102 330,215 dash
text 365 160 small | diffuse
arrow 370,62 450,10
text 505 22 small | reflected to space
line 30,217 570,217
box p 230 217 120 20 | Collector
arrow 470,217 360,225
text 500 200 small | reflected (albedo)
```

#### Components
1. **Beam radiation (I_b):** arrives straight from the sun without scattering. It casts shadows and is the only part that concentrators can focus.
2. **Diffuse radiation (I_d):** scattered by air molecules, dust and clouds; comes from the whole sky.
3. **Reflected radiation (I_r):** reflected from the ground onto a tilted surface.
4. **Global radiation** on a horizontal surface: I_g = I_b cos θ_z + I_d.

#### Loss in the atmosphere
1. **Absorption:** ozone absorbs ultraviolet; water vapour and CO₂ absorb infrared.
2. **Scattering** by molecules and dust.
3. **Air mass (AM):** path length through the atmosphere relative to the vertical, AM ≈ 1 / cos θ_z. Panels are rated at **AM 1.5, 1000 W/m², 25 °C**.

#### Important terms
| Term | Meaning | Unit |
|---|---|---|
| Irradiance | Power per unit area | W/m² |
| Insolation | Energy per unit area over a time | kWh/m² per day |
| Solar constant | Irradiance outside the atmosphere | 1367 W/m² |
| Sun peak hours | Equivalent hours at 1000 W/m² | h/day |

#### Solar angles
Latitude (φ), declination (δ), hour angle (ω), tilt (β) and zenith angle (θ_z) fix the sun's position:

cos θ_z = sin φ sin δ + cos φ cos δ cos ω

#### Measuring instruments
1. **Pyranometer:** global radiation; with a shading ring it reads diffuse radiation.
2. **Pyrheliometer:** beam radiation, with a narrow tube that follows the sun.
3. **Sunshine recorder:** hours of bright sunshine, burnt on a card by a glass sphere.

**Conclusion:** the useful radiation at a site depends on latitude, season, time and sky condition. Flat plate collectors and PV use beam plus diffuse radiation, while concentrators use only the beam part.

### L u2-fpc | u2.fpc | What is a flat plate collector? Explain its construction, working, materials, applications and performance.
A **flat plate collector (FPC)** is a solar heat exchanger that absorbs **beam and diffuse** radiation on a flat blackened plate and transfers the heat to a fluid (water or air). It has a concentration ratio of 1, needs no tracking and works up to about **60–80 °C**.

```fig 600x270 | Construction of a liquid flat plate collector (cross-section)
box g 90 60 380 14 soft |
box a 90 105 380 12 hl |
circle t1 140 128 11 |
circle t2 210 128 11 |
circle t3 280 128 11 |
circle t4 350 128 11 |
circle t5 420 128 11 |
box i 90 142 380 44 soft | Insulation (glass wool)
box c1 74 50 16 152 |
box c2 470 50 16 152 |
box b 74 186 412 16 |
arrow 180,8 200,56 hl
arrow 300,8 320,56 hl
text 125 22 small | solar radiation
line 470,67 500,67
text 545 67 small | glass cover
line 440,111 500,100
text 547 100 small | absorber plate
line 431,128 500,135
text 545 135 small | fluid tubes
line 486,194 500,194
text 540 194 small | casing
text 280 90 small muted | air gap
arrow 20,240 90,240
text 102 240 small left | cold water in at bottom header → hot water out at top header
```

#### Parts and materials
| Part | Function | Material |
|---|---|---|
| **Cover** | Lets sunlight in, traps heat (greenhouse effect) | Toughened low-iron glass, 1 or 2 sheets |
| **Absorber plate** | Absorbs radiation | Copper, aluminium or steel with selective coating |
| **Tubes and headers** | Carry the fluid | Copper, 10–15 mm diameter |
| **Insulation** | Cuts back and side loss | Glass wool, rock wool, polyurethane foam |
| **Casing** | Support and weather protection | Aluminium or galvanised steel |

#### Working
1. Sunlight passes through the glass and is absorbed by the plate.
2. The plate heats up; the glass is opaque to its long-wave radiation, so heat is trapped.
3. Heat flows by conduction to the tubes and by convection to the water.
4. Hot water, being lighter, rises to the insulated tank and cold water replaces it (**thermosyphon**), or a pump is used.

#### Performance
Useful heat (Hottel-Whillier-Bliss equation):

Q_u = A F_R [ I (τα) − U_L (T_i − T_a) ]

Efficiency η = Q_u / (A I) = F_R (τα) − F_R U_L (T_i − T_a) / I

A graph of η against (T_i − T_a)/I is a **straight line** that falls with slope F_R U_L.

```fig 420x190 | Efficiency line of a flat plate collector
line 60,150 390,150
line 60,150 60,20
line 60,45 340,150 hl
text 150 40 small | intercept F_R(τα)
text 290 100 small | slope −F_R U_L
text 225 170 small muted | (T_i − T_a) / I
text 45 85 small muted | η
```

#### Factors that improve performance
Selective coating, low-iron or double glazing, small tube spacing, good insulation, low inlet temperature, correct tilt (about the latitude), clean glass.

#### Applications
Domestic and hotel hot water, space heating, swimming pools, drying, preheating of boiler feed water.

#### Advantages
Simple, no tracking, uses diffuse light, low maintenance, long life. **Limits:** low temperature, large heat loss area, not suited to power generation.

**Conclusion:** the flat plate collector is the best choice below about 80 °C. Its efficiency is highest when the fluid is only a little warmer than the surroundings.

### L u2-types | u2.focusing,u2.fpc | Classify solar collectors and explain their working principle, advantages, disadvantages and uses.
A **solar collector** absorbs solar radiation and gives the heat to a working fluid. Collectors are classed as **non-concentrating** (absorber area = aperture area) and **concentrating** (mirrors or lenses focus light on a small absorber).

```fig 600x250 | Classification of solar thermal collectors
box r 210 8 180 36 hl | Solar collectors
box n 70 80 180 36 | Non-concentrating
box c 350 80 180 36 | Concentrating
box n1 10 165 90 60 soft | Flat plate:\nliquid, air
box n2 110 165 100 60 soft | Evacuated\ntube
box c0 225 165 100 60 soft | CPC\n(low ratio)
box c1 335 165 120 60 soft | Line focus: trough,\nlinear Fresnel
box c2 465 165 125 60 soft | Point focus: dish,\ncentral receiver
arrow r n
arrow r c
arrow n n1
arrow n n2
arrow c c0
arrow c c1
arrow c c2
```

#### 1. Flat plate collector
A blackened plate under glass heats water or air flowing in tubes or ducts. It gives up to about 80 °C.

#### 2. Evacuated tube collector
The absorber lies inside a glass tube with a **vacuum**, which removes convection loss. It gives about 60–150 °C and works well in cold climates.

#### 3. Compound parabolic collector (CPC)
Two parabolic side mirrors funnel light onto the absorber. With a ratio of about 2–5 it needs only seasonal tilt adjustment.

#### 4. Parabolic trough and linear Fresnel
A curved mirror, or rows of flat mirrors, focuses light on a **line**. One-axis tracking; about 150–400 °C.

#### 5. Dish and central receiver
Light is focused on a **point**. Two-axis tracking; about 500–1000 °C.

#### Comparison
| Collector | Temperature | Tracking | Advantage | Disadvantage | Use |
|---|---|---|---|---|---|
| Flat plate | < 80 °C | None | Cheap, uses diffuse light | Low temperature | Water heating |
| Evacuated tube | 60–150 °C | None | Low heat loss | Fragile glass | Hot water, cooling |
| CPC | 80–200 °C | Seasonal | Accepts some diffuse light | More reflector area | Process heat |
| Trough | 150–400 °C | One axis | Proven for power | Beam light only | Steam plants |
| Dish | 500–1000 °C | Two axes | Highest efficiency | Costly, small units | Stirling engines, cooking |
| Central receiver | 500–1000 °C | Two axes | Large output, storage | Large land, high cost | Power plants |

#### Advantages of the flat plate type over concentrating types
1. It uses both beam and diffuse radiation, so it works on hazy days.
2. It needs no tracking, so it is cheaper and stronger.
3. It needs little maintenance.

**Conclusion:** choose the collector by the **temperature needed**: flat plate or evacuated tube for hot water, trough for steam, and tower or dish for high-temperature power.

### L u2-focusing | u2.focusing | Explain the different types of focusing collectors: working principle, materials, making, applications and performance.
A **focusing (concentrating) collector** uses mirrors or lenses to focus **beam radiation** from a large aperture onto a small absorber. Heat loss depends on absorber area, so a small absorber reaches a high temperature with good efficiency.

```fig 600x260 | Parabolic trough (line focus) and paraboloid dish (point focus)
path hl | M 40 90 Q 140 240 240 90
circle r 140 118 12 | 
text 140 95 small | receiver tube
arrow 60,20 60,112
arrow 60,118 130,118
arrow 220,20 220,112
arrow 220,118 151,118
line 140,165 140,215
text 140 232 small | trough: one-axis tracking
path hl | M 360 90 Q 450 230 540 90
box d 438 78 24 20 |
text 450 60 small | receiver / engine
arrow 380,20 380,115
arrow 382,118 440,96
arrow 520,20 520,115
arrow 518,118 461,96
line 450,160 450,215
text 450 232 small | dish: two-axis tracking
```

#### Types
1. **Parabolic trough:** parabola-shaped mirror with a receiver tube at the focal line inside an evacuated glass envelope. C ≈ 30–80, up to about 400 °C with thermal oil.
2. **Linear Fresnel reflector:** many long, nearly flat mirrors reflect light on a fixed overhead tube. Cheaper and lighter, slightly less efficient.
3. **Paraboloid dish:** focuses to a point; C up to 1000 or more, 700–1000 °C; drives a Stirling engine or cooker.
4. **Central receiver:** a field of heliostats focuses on a tower; C ≈ 300–1000.
5. **Fresnel lens and CPC:** a lens or paired parabolic mirrors for medium temperature.

#### Materials
| Part | Material |
|---|---|
| Reflector | Silvered low-iron glass, polished aluminium, metallised polymer film |
| Absorber | Steel or copper tube with selective coating |
| Cover | Borosilicate glass tube, evacuated |
| Fluid | Thermal oil, water-steam, molten salt, air |
| Structure | Galvanised steel, aluminium |

#### Making of a concentrator
1. Choose the aperture and focal length from the temperature needed.
2. Bend or mould the glass or metal sheet to a parabola (y = x² / 4f).
3. Silver and seal the reflecting surface.
4. Fix it to a rigid frame, and mount the receiver on the focal line or point.
5. Add the tracking drive, then align and test the focus.

#### Performance parameters
1. **Concentration ratio** C = A_a / A_r
2. **Optical efficiency** η_o = ρ τ α γ (reflectivity, transmissivity, absorptivity, intercept factor)
3. **Thermal efficiency** η = η_o − U_L (T_r − T_a) / (C I_b)
4. **Tracking accuracy** and acceptance angle

The loss term is divided by **C**, which is why concentrators stay efficient at high temperature.

#### Applications
Power generation, industrial steam, solar cooking (Shirdi and Mount Abu steam kitchens), desalination, solar furnaces.

#### Limitations
Uses only beam radiation, needs tracking and regular mirror cleaning, and has higher cost and wind load.

**Conclusion:** focusing collectors trade simplicity for temperature. They are essential wherever heat above about 150 °C is required.

### L u2-plant | u2.plant | Describe a solar thermal power plant and its process with a flow diagram.
A **solar thermal power plant** first turns sunlight into **heat**, then uses the heat to raise steam that drives a turbine and generator on the **Rankine cycle**. It is also called concentrated solar power (CSP).

```fig 600x280 | Flow diagram of a solar thermal power plant with storage
circle s 45 40 26 hl | Sun
box f 15 110 110 60 | Solar field\n(collectors)
box st 160 20 110 60 soft | Hot storage\ntank
box hx 160 125 110 60 | Heat exchanger /\nsteam generator
box t 320 60 90 55 hl | Steam\nturbine
box g 460 60 90 55 | Generator
box c 320 165 90 50 | Condenser
box ct 460 165 90 50 | Cooling\ntower
box p 200 225 70 36 | Pump
arrow s f
arrow f hx
arrow f st
arrow st hx
arrow hx t
text 290 88 small | steam
arrow t g
arrow t c
arrow c ct both
poly 365,215 365,243 270,243
arrow p hx
poly 160,175 70,175 70,170
text 110 192 small muted | cooled oil
```

#### Process, step by step
1. **Collection:** troughs or heliostats focus beam radiation on a receiver.
2. **Heat transfer:** thermal oil (up to about 390 °C) or molten salt (up to about 565 °C) carries the heat.
3. **Storage:** surplus hot fluid charges a tank for use after sunset.
4. **Steam generation:** the fluid boils water in a heat exchanger.
5. **Expansion:** steam turns the turbine and generator.
6. **Condensation:** exhaust steam becomes water, and the pump sends it back.

#### Types by temperature
| Class | Collector | Temperature | Cycle efficiency |
|---|---|---|---|
| **Low** | Flat plate, solar pond | < 100 °C | About 5–10%, organic fluid |
| **Medium** | Parabolic trough, Fresnel | 150–400 °C | About 35–38% |
| **High** | Central receiver, dish | 500–1000 °C | About 40% or more |

The overall solar-to-electric efficiency is about 12–20%, being the product of collector, cycle and generator efficiency.

#### Advantages
1. Heat storage gives power after sunset, unlike PV without batteries.
2. Uses standard steam turbines, which add inertia to the grid.
3. Can be combined with coal, gas or biomass firing.

#### Limitations
1. Needs strong **beam radiation**, so it suits only deserts and dry regions.
2. High capital cost and large land area.
3. Needs cooling water and mirror washing in dry areas.
4. Costlier per unit than PV at present.

**Examples:** the Godawari trough plant (50 MW, Rajasthan), Megha Engineering's trough plant (50 MW, Andhra Pradesh), Noor Ouarzazate (Morocco) and SEGS (USA).

**Conclusion:** the plant is a normal steam station with the boiler replaced by a solar field. Its strength is cheap heat storage; its weakness is cost.

### L u2-tower | u2.plant | Describe the central receiver tower system and the temperature range obtained with it.
A **central receiver (power tower) system** uses hundreds or thousands of sun-tracking mirrors called **heliostats** to reflect beam radiation onto a single receiver on top of a tower. The heat drives a steam or gas turbine.

```fig 600x280 | Central receiver tower plant with molten-salt storage
circle s 60 35 26 hl | Sun
box h1 20 215 50 12 bold |
box h2 85 215 50 12 bold |
box h3 150 215 50 12 bold |
text 110 245 small | heliostat field
box tw 262 80 16 150 |
box rc 236 45 68 35 hl | Receiver
arrow s h1
arrow s h2 
arrow s h3
arrow 45,213 234,56 hl
arrow 110,213 234,66 hl
arrow 175,213 236,79 hl
text 270 245 small | tower
box ht 330 45 90 45 soft | Hot tank\n565 °C
box ct 330 180 90 45 soft | Cold tank\n290 °C
box sg 450 110 60 50 | Steam\ngen.
box t 535 105 60 60 | Turbine,\ngen.
arrow rc ht
arrow ht sg
arrow sg ct
arrow ct 279,200
arrow sg t
```

#### Main parts
1. **Heliostats:** nearly flat mirrors of up to about 150 m² each with two-axis, computer-controlled tracking.
2. **Tower:** about 50–250 m high, so that mirrors do not block one another.
3. **Receiver:** external tubes or a cavity, where the flux may reach several hundred kW/m².
4. **Heat transfer fluid:** water-steam, molten nitrate salt (60% NaNO₃ + 40% KNO₃), liquid sodium or air.
5. **Storage tanks and power block:** steam generator, turbine, generator, condenser.

#### Working
1. Each heliostat follows the sun and keeps its image fixed on the receiver.
2. Cold salt at about 290 °C is pumped up and leaves at about 565 °C.
3. Hot salt is stored, and is sent to the steam generator when power is needed.
4. Steam drives the turbine; the cooled salt returns to the cold tank.

#### Temperature range
| Receiver fluid | Temperature |
|---|---|
| Water-steam | about 250–550 °C |
| Molten nitrate salt | about 290–565 °C |
| Liquid sodium | up to about 800 °C |
| Air or gas | about 700–1000 °C and above |

In general the system works at **about 500–1000 °C**, with a concentration ratio of about 300–1000. High temperature gives higher cycle efficiency.

#### Advantages
- High temperature and efficiency
- Short pipe runs, because only light travels across the field
- Large, cheap storage: many hours of night operation

#### Limitations
- High capital cost and large flat land
- Only beam radiation is useful
- Accurate tracking and mirror cleaning needed
- Glare and bird deaths near the receiver

**Examples:** Solar Two and Ivanpah (USA), Gemasolar (Spain, 15 h storage) and the ACME tower (Bikaner, Rajasthan, 2.5 MW).

**Conclusion:** the tower gives the highest temperatures of the large solar thermal systems, and is well suited to round-the-clock solar power with molten-salt storage.

### L u2-pond | u2.pond | Draw a solar pond electric power plant with a cooling tower and explain its working.
A **solar pond** is a shallow body of salt water (about 1–3 m deep) that collects and **stores** solar heat. In a solar pond power plant, the hot brine boils an organic fluid that drives a turbine.

```fig 600x290 | Solar pond based electric power plant with cooling tower
box u 10 60 200 26 | UCZ: cool, low salt
box n 10 86 200 50 soft | NCZ: salt gradient\n(insulation)
box l 10 136 200 46 hl | LCZ: hot brine 70–90 °C
arrow 60,15 80,56 hl
arrow 120,15 140,56 hl
text 175 25 small | sunlight
box e 270 120 90 60 | Evaporator\n(boiler)
box t 400 40 90 50 | Vapour\nturbine
box g 520 40 70 50 | Generator
box c 400 170 90 50 | Condenser
box ct 520 165 70 60 soft | Cooling\ntower
box p 292 225 86 34 | Feed pump
arrow 210,148 270,148 | hot
poly 300,180 300,205 110,205 110,182
text 200 217 small | cooled brine
poly 315,120 315,65 400,65
text 345 52 small | organic vapour
arrow t g
arrow t c
arrow c ct both
poly 445,220 445,242 378,242
arrow p e
```

#### Principle
In an ordinary pond, hot water rises and loses heat at the surface. Here salt (NaCl or MgCl₂) concentration **increases with depth**, so the bottom water stays denser even when hot. Convection stops and heat is trapped.

#### Zones
| Zone | Thickness | Role |
|---|---|---|
| **Upper convective (UCZ)** | 0.2–0.5 m | Cool, near ambient |
| **Non-convective (NCZ)** | 1–1.5 m | Transparent insulation |
| **Lower convective (LCZ)** | 0.5–1 m or more | Collects and stores heat |

#### Working
1. Sunlight reaches the dark bottom and heats the brine to about 70–90 °C.
2. Hot brine from the LCZ is pumped through the **evaporator** and returns to the pond bottom.
3. An organic fluid with a low boiling point boils in the evaporator (**organic Rankine cycle**).
4. The vapour turns the turbine and generator.
5. It condenses in the **condenser**, cooled by water that rejects heat in the **cooling tower**.
6. The feed pump returns the liquid to the evaporator.

#### Performance
Pond collection efficiency is about 15–25%. With an 85 °C source and a 30 °C sink, the Carnot limit is 55 / 358 = 15%, so real solar-to-electric efficiency is only about **1–2%**.

#### Advantages
Cheap large-area collector, **built-in storage** for night and cloudy days, uses diffuse light, can use waste brine.

#### Limitations
Large land area, salt and water supply, evaporation, need to maintain the gradient and clarity, risk of brine leakage, low efficiency.

#### Applications
Process heat, desalination, salt production, space heating and power. **Examples:** Bhuj, Gujarat (6000 m², process heat for a dairy) and Beit Ha'Arava, Israel (5 MW).

**Conclusion:** the solar pond joins collector and storage in one low-cost unit. It suits hot, sunny places with cheap land and salt, mainly for heat rather than power.

### L u2-storage | u2.storage | Explain thermal energy storage methods used in solar heating and cooling systems.
**Thermal energy storage (TES)** stores heat or cold for later use. It is important because solar energy is available only in the day, varies with clouds and season, and rarely matches the time of demand.

```fig 600x250 | Solar heating system with a storage tank
box c 20 60 100 70 hl | Solar\ncollector
box s 220 40 120 110 soft | Storage tank\nhot (top)\n\ncold (bottom)
box a 400 40 80 45 | Auxiliary\nheater
box l 510 40 80 90 | House\n(load)
circle p 170 180 20 | Pump
arrow 120,72 220,72 | hot
poly 260,150 260,180 190,180
poly 150,180 70,180 70,130
arrow 340,62 400,62
arrow 480,62 510,62
poly 550,130 550,140 340,140
text 440 155 small | cool return
```

#### 1. Sensible heat storage: Q = m c ΔT
The material gets hotter without changing phase.
- **Liquids:** **water** is the best below 100 °C (c = 4.19 kJ/kg K, cheap, also the transport fluid). In a tank, hot water stays on top (**stratification**). Thermal oils and **molten salts** are used above 100 °C.
- **Solids:** a **packed bed of rocks or pebbles** (2–5 cm) with air collectors; concrete, bricks and ground for high temperature or seasonal storage. No leakage or freezing, but c is only about 0.8–0.9 kJ/kg K, so more volume is needed.

#### 2. Latent heat storage: Q = m L
A **phase change material (PCM)** melts while charging and solidifies while giving heat at nearly constant temperature. Examples: paraffin wax, Glauber's salt (Na₂SO₄·10H₂O, melts at about 32 °C) and **ice** for cooling. It is compact, but has low conductivity, supercooling and higher cost.

#### 3. Thermochemical storage
Heat drives a reversible reaction such as Ca(OH)₂ ⇌ CaO + H₂O, and the reverse reaction gives it back. It has very high density and almost no loss over time, but is complex.

#### Comparison
| Basis | Sensible | Latent | Thermochemical |
|---|---|---|---|
| Energy density | Low | Medium to high | Highest |
| Temperature while discharging | Falls | Nearly constant | Constant |
| Cost, maturity | Cheap, mature | Moderate | Costly, developing |
| Storage time | Hours to days | Hours to days | Months |

**Example:** 1000 kg of water heated from 30 °C to 70 °C stores 1000 × 4.19 × 40 = 167,600 kJ ≈ **46.6 kWh**. Rock would need nearly five times the mass.

#### Use in solar cooling
1. Hot-water tanks feed the generator of an **absorption chiller** (LiBr-water).
2. **Chilled water or ice** is made in the daytime and used in the evening.
3. PCM boards in walls and ceilings absorb daytime heat.

#### Selection factors
Temperature range, duration, volume, heat loss, cost, safety and cycle life.

**Conclusion:** water tanks and rock beds are the simplest and most common stores. PCM and ice save space, and molten salt is preferred for power plants.

### L u2-apps | u2.apps | Describe the direct and indirect applications of solar energy and its limitations.
**Direct applications** use the sun's radiation itself, as heat or as light. **Indirect applications** use energy forms that the sun has already created in nature, such as wind, biomass, hydro power and ocean heat.

```fig 600x250 | Direct and indirect uses of solar energy
circle s 300 40 30 hl | Sun
box d 90 95 160 36 | Direct
box i 350 95 160 36 | Indirect
box d1 10 170 105 60 soft | Heat: cooking,\ndrying, water,\npower
box d2 125 170 110 60 soft | Photovoltaic:\nlighting, pumps,\nplants
box i1 270 170 70 60 soft | Wind
box i2 350 170 75 60 soft | Biomass
box i3 435 170 70 60 soft | Hydro
box i4 515 170 78 60 soft | Wave,\nOTEC
arrow s d
arrow s i
arrow d d1
arrow d d2
arrow i i1
arrow i i2
arrow i i3
arrow i i4
```

#### Direct thermal applications
1. **Water heating:** flat plate or evacuated tube collectors for homes, hotels and hospitals.
2. **Space heating and cooling:** passive design (Trombe wall) or active systems; absorption chillers for cooling.
3. **Solar cooking:** box cooker (about 100–140 °C) and dish cooker.
4. **Solar drying:** crops, fish, timber, with less dust and spoilage than open drying.
5. **Solar distillation:** a solar still evaporates salt water and condenses it on sloping glass, giving about 2–5 litres/m² per day.
6. **Power and process heat:** troughs, towers, solar ponds, furnaces.

#### Direct photovoltaic applications
Street lights, water pumps (the PM-KUSUM scheme), rooftop plants, telecom towers, satellites and solar parks.

#### Indirect applications
| Form | How the sun creates it | Use |
|---|---|---|
| **Wind** | Unequal heating of the air | Electricity, water pumping |
| **Biomass** | Photosynthesis | Heat, biogas, biofuel, power |
| **Hydro** | Evaporation and rain | Hydroelectric power |
| **Wave** | Wind blowing over the sea | Wave power plants |
| **OTEC** | Warm surface and cold deep water | Power, desalination |

#### Limitations of solar thermal energy
1. **Dilute:** at most about 1 kW/m², so a large area is required.
2. **Intermittent:** none at night, less in cloudy and rainy seasons.
3. **Storage** adds cost, loss and space.
4. **High initial cost** and long payback in some uses.
5. Concentrators need clear skies, tracking and cleaning.
6. Water collectors face **scaling, corrosion and freezing**.
7. Heat cannot be carried far without loss.

**Conclusion:** solar energy meets low-temperature heat needs very economically and also drives most other renewable sources. Storage and hybrid systems reduce its main limit, intermittency.

### N u2-num | u2.fpc,u2.radiation | A flat plate collector of 2 m² receives 800 W/m². Find its useful heat, efficiency and the water temperature rise.
**Given:** A = 2 m², I = 800 W/m², (τα) = 0.80, U_L = 5 W/m² K, F_R = 0.90, water inlet T_i = 50 °C, ambient T_a = 25 °C, water flow ṁ = 0.02 kg/s, c_p = 4186 J/kg K.

```fig 600x190 | Energy balance of the collector
box p 210 70 180 50 hl | Absorber plate
arrow 300,12 300,68
text 385 32 small | incident: 1600 W
arrow 390,95 520,95
text 465 80 small | useful: 927 W
arrow 210,95 80,95 dash
text 140 80 small | heat + optical losses
arrow 300,120 300,165 dash
text 300 177 small | losses total 673 W
```

#### Formula
Q_u = A F_R [ I (τα) − U_L (T_i − T_a) ]

#### Step 1: Absorbed radiation
I (τα) = 800 × 0.80 = **640 W/m²**

This is the solar power that passes the glass and is absorbed by the plate. The remaining 20% is lost by reflection and absorption in the cover.

#### Step 2: Heat loss term
U_L (T_i − T_a) = 5 × (50 − 25) = **125 W/m²**

#### Step 3: Useful heat
Q_u = 2 × 0.90 × (640 − 125) = 1.8 × 515 = **927 W**

#### Step 4: Efficiency
η = Q_u / (A I) = 927 / (2 × 800) = 927 / 1600 = **57.9%**

#### Step 5: Rise in water temperature
ΔT = Q_u / (ṁ c_p) = 927 / (0.02 × 4186) = **11.1 °C**

Outlet temperature = 50 + 11.1 = **61.1 °C**

#### Step 6: Effect of inlet temperature
| Inlet T_i | Loss term (W/m²) | Q_u (W) | Efficiency |
|---|---|---|---|
| 25 °C | 0 | 1152 | 72.0% |
| 50 °C | 125 | 927 | 57.9% |
| 80 °C | 275 | 657 | 41.1% |

The efficiency falls in a straight line as the inlet gets hotter, exactly as the performance graph of a flat plate collector shows.

#### Step 7: Stagnation condition
When no heat is removed, I (τα) = U_L (T_p − T_a), so T_p − T_a = 640 / 5 = 128 °C and the plate could reach about 25 + 128 = **153 °C**. This is why a collector should not be left dry in strong sun.

**Conclusion:** the collector delivers 927 W at 57.9% efficiency and heats the water by about 11 °C. To improve it, lower the inlet temperature or reduce U_L with a selective coating or a second glass cover.
