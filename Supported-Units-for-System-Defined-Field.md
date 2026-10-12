The field type `System-defined` allows the addition of values with associated units. These units are typically aligned with established standards in the research field but should also adhere to common conventions and definitions. Depending on the unit chosen, various conversions may be available.


### #### 🍎I cannot find the specific units I need, what should I do?

If you cannot find the specific units you require, please add them to [this discussion](https://github.com/LabIMotion/labimotion/discussions/13) and provide the information as follows:

- Application Field:
- The unit you are seeking:
- Description of how you intend to use it in your application:

</details>

### QUDT IRIs

Each unit below links to its [QUDT](https://qudt.org) IRI (QUDT 3.5.2) where QUDT has an exact match: the same unit with the same conversion factor. "No exact QUDT unit" means QUDT 3.5.2 has no such unit; the entry is not mapped to a near match. Where a label on this page can be read two ways, the IRI follows the unit LabIMotion stores, and a note under the heading says so.

Each section also names its QUDT quantity kind: what the field measures. Units alone cannot always say this; for example, `unit:PERCENT` serves Percentage, Mass fraction and Volume fraction. The quantity kind follows the meaning of the field, even where QUDT does not link every unit to it. Sections without a quantity kind have no fitting kind in QUDT 3.5.2.

# List

- [Acceleration](#accelration)
- [Agitation](#agitation)
- [Amount enzyme as μmol/min](#amount-enzyme-as-μmolmin)
- [Amount of substance](#amount-of-substance)
- [Areal density](#areal-density)
- [Chem. concentration (Molarity)](#chem-concentration-molarity)
- [Chem. distances](#chem-distances)
- [Concentration](#concentration)
- [Conductivity](#conductivity)
- [C-Rate](#c-rate)
- [Currency](#currency)
- [Current](#current)
- [Degree](#degree)
- [Density](#density)
- [Dimensionless Concentration](#dimensionless-concentration)
- [Duration](#duration)
- [Elastic modulus](#elastic-modulus)
- [Electric Charge in C](#electric-charge-in-c)
- [Electric Charge per mol](#electric-charge-per-mol)
- [Electric field](#electric-field)
- [Electrical Capacity](#electrical-capacity)
- [Electrical Potential](#electrical-potential)
- [Energy](#energy)
- [Enzyme activity](#enzyme-activity)
- [Faraday (Fd)](#faraday-fd)
- [Flow rate](#flow-rate)
- [Free Energy](#free_energy)
- [Frequency](#frequency)
- [Heating rate](#heating-rate)
- [Length](#length)
- [Magnetic flux density/inductivity](#magnetic-flux-densityinductivity)
- [Mass](#mass)
- [Mass fraction](#mass-fraction)
- [Mass loading](#mass-loading)
- [Mass of molecule](#mass-of-molecule)
- [Molar Conductivity](#molar-conductivity)
- [Molar Entropy](#molar_entropy)
- [Molecular weight](#molecular-weight)
- [Percentage](#percentage)
- [Pressure](#pressure)
- [Process rate](#process_rate)
- [Power](#power)
- [Rate constant](#rate_constant)
- [Reaction rate](#reaction-rate)
- [Scan Rate](#scan-rate)
- [Specific Current](#specific-current)
- [Specific Electrical Capacity](#specific-electrical-capacity)
- [Specific Surface Area](#specific-surface-area)
- [Specific Volume](#specific-volume)
- [Speed](#speed)
- [Subatomic length](#subatomic-length)
- [Surface](#surface)
- [Temperature](#temperature)
- [Tensile force](#tensile-force)
- [Tensile stress](#tensile-stress)
- [Turnover number](#turnover-number)
- [(Dynamic) Viscosity](#dynamic-viscosity)
- [(Kinematic) Viscosity](#kinematic-viscosity)
- [Voltage](#voltage)
- [Volume fraction](#volume-fraction)
- [Volumes](#volumes)


# Details

## Acceleration

Quantity kind: [`quantitykind:Acceleration`](http://qudt.org/vocab/quantitykind/Acceleration)

- mm/s² — [`unit:MilliM-PER-SEC2`](http://qudt.org/vocab/unit/MilliM-PER-SEC2)

## Agitation

Quantity kind: [`quantitykind:RotationalFrequency`](http://qudt.org/vocab/quantitykind/RotationalFrequency)

- rpm — [`unit:REV-PER-MIN`](http://qudt.org/vocab/unit/REV-PER-MIN)

## Amount enzyme as μmol/min

Quantity kind: [`quantitykind:CatalyticActivity`](http://qudt.org/vocab/quantitykind/CatalyticActivity)

- U — [`unit:ENZ`](http://qudt.org/vocab/unit/ENZ)
- mU — no exact QUDT unit
- kat — [`unit:KAT`](http://qudt.org/vocab/unit/KAT)
- mkat — [`unit:MilliKAT`](http://qudt.org/vocab/unit/MilliKAT)
- µkat — [`unit:MicroKAT`](http://qudt.org/vocab/unit/MicroKAT)
- nkat — [`unit:NanoKAT`](http://qudt.org/vocab/unit/NanoKAT)

## Amount of substance

Quantity kind: [`quantitykind:AmountOfSubstance`](http://qudt.org/vocab/quantitykind/AmountOfSubstance)

> QUDT note: the IRIs follow the stored unit (mol). In standard usage M means mol/L (molar), not mol.

(available from LabIMotion 1.3.0)

- mol (M) — [`unit:MOL`](http://qudt.org/vocab/unit/MOL)
- mmol (mM) — [`unit:MilliMOL`](http://qudt.org/vocab/unit/MilliMOL)
- µmol (µM) — [`unit:MicroMOL`](http://qudt.org/vocab/unit/MicroMOL)
- nmol (nM) — [`unit:NanoMOL`](http://qudt.org/vocab/unit/NanoMOL)
- pmol (pM) — [`unit:PicoMOL`](http://qudt.org/vocab/unit/PicoMOL)

## Areal density

Quantity kind: [`quantitykind:MassPerArea`](http://qudt.org/vocab/quantitykind/MassPerArea)

(planned for next release)

- kg/m2 — [`unit:KiloGM-PER-M2`](http://qudt.org/vocab/unit/KiloGM-PER-M2)
- t/m2 — no exact QUDT unit
- kg/cm2 — [`unit:KiloGM-PER-CentiM2`](http://qudt.org/vocab/unit/KiloGM-PER-CentiM2)

## Chem. concentration (Molarity)

Quantity kind: [`quantitykind:AmountOfSubstanceConcentration`](http://qudt.org/vocab/quantitykind/AmountOfSubstanceConcentration)

> QUDT note: the IRIs follow the stored unit (mol/L). Read the labels in parentheses as mol/L, not M/L.

(available from LabIMotion 1.3.0)

- mol/L (M/L) — [`unit:MOL-PER-L`](http://qudt.org/vocab/unit/MOL-PER-L)
- mmol/L (mM/L) — [`unit:MilliMOL-PER-L`](http://qudt.org/vocab/unit/MilliMOL-PER-L)
- µmol/L (µM/L) — [`unit:MicroMOL-PER-L`](http://qudt.org/vocab/unit/MicroMOL-PER-L)
- nmol/L (nM/L) — [`unit:NanoMOL-PER-L`](http://qudt.org/vocab/unit/NanoMOL-PER-L)
- pmol/L (pM/L) — [`unit:PicoMOL-PER-L`](http://qudt.org/vocab/unit/PicoMOL-PER-L)

## Chem. distances

Quantity kind: [`quantitykind:Length`](http://qudt.org/vocab/quantitykind/Length)

- Å — [`unit:ANGSTROM`](http://qudt.org/vocab/unit/ANGSTROM)

## Concentration

Quantity kind: [`quantitykind:MassConcentration`](http://qudt.org/vocab/quantitykind/MassConcentration)

- ng/L — [`unit:NanoGM-PER-L`](http://qudt.org/vocab/unit/NanoGM-PER-L)
- mg/L — [`unit:MilliGM-PER-L`](http://qudt.org/vocab/unit/MilliGM-PER-L)
- g/L — [`unit:GM-PER-L`](http://qudt.org/vocab/unit/GM-PER-L)

## Conductivity

Quantity kind: [`quantitykind:ElectricConductivity`](http://qudt.org/vocab/quantitykind/ElectricConductivity)

- S/m — [`unit:S-PER-M`](http://qudt.org/vocab/unit/S-PER-M)
- mS/cm (planned for next release) — [`unit:MilliS-PER-CentiM`](http://qudt.org/vocab/unit/MilliS-PER-CentiM)

## Currency

Quantity kind: [`quantitykind:Currency`](http://qudt.org/vocab/quantitykind/Currency)

(available from LabIMotion 2.3.0)

- EUR — [`unit:CCY_EUR`](http://qudt.org/vocab/unit/CCY_EUR)
- CHF — [`unit:CCY_CHF`](http://qudt.org/vocab/unit/CCY_CHF)
- GBP — [`unit:CCY_GBP`](http://qudt.org/vocab/unit/CCY_GBP)
- USD — [`unit:CCY_USD`](http://qudt.org/vocab/unit/CCY_USD)
- JPY — [`unit:CCY_JPY`](http://qudt.org/vocab/unit/CCY_JPY)

## Current

Quantity kind: [`quantitykind:ElectricCurrent`](http://qudt.org/vocab/quantitykind/ElectricCurrent)

- A — [`unit:A`](http://qudt.org/vocab/unit/A)
- mA — [`unit:MilliA`](http://qudt.org/vocab/unit/MilliA)
- µA — [`unit:MicroA`](http://qudt.org/vocab/unit/MicroA)
- nA — [`unit:NanoA`](http://qudt.org/vocab/unit/NanoA)

## C-Rate

(available from LabIMotion 2.0.0)

- 1/h — [`unit:PER-HR`](http://qudt.org/vocab/unit/PER-HR)

## Degree

Quantity kind: [`quantitykind:PlaneAngle`](http://qudt.org/vocab/quantitykind/PlaneAngle)

- ° — [`unit:DEG`](http://qudt.org/vocab/unit/DEG)

## Density

Quantity kind: [`quantitykind:Density`](http://qudt.org/vocab/quantitykind/Density)

- g/cm<sup>3</sup> — [`unit:GM-PER-CentiM3`](http://qudt.org/vocab/unit/GM-PER-CentiM3)
- kg/l — [`unit:KiloGM-PER-L`](http://qudt.org/vocab/unit/KiloGM-PER-L)

## Dimensionless Concentration

Quantity kind: [`quantitykind:DimensionlessRatio`](http://qudt.org/vocab/quantitykind/DimensionlessRatio)

(available from LabIMotion 2.0.0)

- ppm — [`unit:PPM`](http://qudt.org/vocab/unit/PPM)
- ppb — [`unit:PPB`](http://qudt.org/vocab/unit/PPB)

## Duration

Quantity kind: [`quantitykind:Time`](http://qudt.org/vocab/quantitykind/Time)

> QUDT note: m here means minute (`unit:MIN`), not metre.

- d — [`unit:DAY`](http://qudt.org/vocab/unit/DAY)
- h — [`unit:HR`](http://qudt.org/vocab/unit/HR)
- m — [`unit:MIN`](http://qudt.org/vocab/unit/MIN)
- s — [`unit:SEC`](http://qudt.org/vocab/unit/SEC)

## Elastic modulus

Quantity kind: [`quantitykind:ModulusOfElasticity`](http://qudt.org/vocab/quantitykind/ModulusOfElasticity)

- MPa — [`unit:MegaPA`](http://qudt.org/vocab/unit/MegaPA)
- kPa — [`unit:KiloPA`](http://qudt.org/vocab/unit/KiloPA)
- Pa — [`unit:PA`](http://qudt.org/vocab/unit/PA)

## Electric Charge in C

Quantity kind: [`quantitykind:ElectricCharge`](http://qudt.org/vocab/quantitykind/ElectricCharge)

- C — [`unit:C`](http://qudt.org/vocab/unit/C)

## Electric Charge per mol

Quantity kind: [`quantitykind:ElectricChargePerAmountOfSubstance`](http://qudt.org/vocab/quantitykind/ElectricChargePerAmountOfSubstance)

- C/mol — [`unit:C-PER-MOL`](http://qudt.org/vocab/unit/C-PER-MOL)

## Electric field

Quantity kind: [`quantitykind:ElectricFieldStrength`](http://qudt.org/vocab/quantitykind/ElectricFieldStrength)

- V/m — [`unit:V-PER-M`](http://qudt.org/vocab/unit/V-PER-M)

## Electrical Capacity

Quantity kind: [`quantitykind:ElectricCharge`](http://qudt.org/vocab/quantitykind/ElectricCharge)

(available from LabIMotion 2.0.0)

- mAh — [`unit:MilliA-HR`](http://qudt.org/vocab/unit/MilliA-HR)
- Ah — [`unit:A-HR`](http://qudt.org/vocab/unit/A-HR)
- As — [`unit:A-SEC`](http://qudt.org/vocab/unit/A-SEC)
- C — [`unit:C`](http://qudt.org/vocab/unit/C)

## Electrical Potential

Quantity kind: [`quantitykind:ElectricPotentialDifference`](http://qudt.org/vocab/quantitykind/ElectricPotentialDifference)

> QUDT note: the reference electrode (RE, CE) is context, not part of the unit, so these map to plain V and mV.

(available from LabIMotion 2.0.0)

- V vs. RE — [`unit:V`](http://qudt.org/vocab/unit/V)
- mV vs. RE — [`unit:MilliV`](http://qudt.org/vocab/unit/MilliV)
- mV vs. CE — [`unit:MilliV`](http://qudt.org/vocab/unit/MilliV)
- V vs. CE — [`unit:V`](http://qudt.org/vocab/unit/V)

## Energy

Quantity kind: [`quantitykind:Energy`](http://qudt.org/vocab/quantitykind/Energy)

- eV — [`unit:EV`](http://qudt.org/vocab/unit/EV)
- keV — [`unit:KiloEV`](http://qudt.org/vocab/unit/KiloEV)
- J — [`unit:J`](http://qudt.org/vocab/unit/J)
- kJ — [`unit:KiloJ`](http://qudt.org/vocab/unit/KiloJ)
- kWh (planned for next release) — [`unit:KiloW-HR`](http://qudt.org/vocab/unit/KiloW-HR)

## Enzyme activity

- U/L — [`unit:ENZ-PER-L`](http://qudt.org/vocab/unit/ENZ-PER-L)
- U/mL — no exact QUDT unit
- U/g (available from LabIMotion 1.5.0) — no exact QUDT unit
- U/mg (available from LabIMotion 1.5.0) — no exact QUDT unit

## Faraday (Fd)

- Fd — no exact QUDT unit

## Flow rate

Quantity kind: [`quantitykind:VolumeFlowRate`](http://qudt.org/vocab/quantitykind/VolumeFlowRate)

- L/min — [`unit:L-PER-MIN`](http://qudt.org/vocab/unit/L-PER-MIN)
- mL/min — [`unit:MilliL-PER-MIN`](http://qudt.org/vocab/unit/MilliL-PER-MIN)
- µL/min — no exact QUDT unit
- mL/h (available from LabIMotion 2.3.0) — [`unit:MilliL-PER-HR`](http://qudt.org/vocab/unit/MilliL-PER-HR)

## Free Energy/enthalpy

Quantity kind: [`quantitykind:MolarEnergy`](http://qudt.org/vocab/quantitykind/MolarEnergy)

(available from LabIMotion 2.3.0)

- kJ/mol — [`unit:KiloJ-PER-MOL`](http://qudt.org/vocab/unit/KiloJ-PER-MOL)

## Frequency

Quantity kind: [`quantitykind:Frequency`](http://qudt.org/vocab/quantitykind/Frequency)

- MHz — [`unit:MegaHZ`](http://qudt.org/vocab/unit/MegaHZ)
- Hz — [`unit:HZ`](http://qudt.org/vocab/unit/HZ)
- kHz — [`unit:KiloHZ`](http://qudt.org/vocab/unit/KiloHZ)

## Heating rate

Quantity kind: [`quantitykind:TemperaturePerTime`](http://qudt.org/vocab/quantitykind/TemperaturePerTime)

- K/min — [`unit:K-PER-MIN`](http://qudt.org/vocab/unit/K-PER-MIN)
- °C/min (planned for next release) — [`unit:DEG_C-PER-MIN`](http://qudt.org/vocab/unit/DEG_C-PER-MIN)
- °C/s (planned for next release) — [`unit:DEG_C-PER-SEC`](http://qudt.org/vocab/unit/DEG_C-PER-SEC)
- °C/h (planned for next release) — [`unit:DEG_C-PER-HR`](http://qudt.org/vocab/unit/DEG_C-PER-HR)
- K/s (planned for next release) — [`unit:K-PER-SEC`](http://qudt.org/vocab/unit/K-PER-SEC)
- K/h (planned for next release) — [`unit:K-PER-HR`](http://qudt.org/vocab/unit/K-PER-HR)

## Length

Quantity kind: [`quantitykind:Length`](http://qudt.org/vocab/quantitykind/Length)

- mm — [`unit:MilliM`](http://qudt.org/vocab/unit/MilliM)
- cm — [`unit:CentiM`](http://qudt.org/vocab/unit/CentiM)
- m — [`unit:M`](http://qudt.org/vocab/unit/M)

## Magnetic flux density/inductivity

Quantity kind: [`quantitykind:MagneticFluxDensity`](http://qudt.org/vocab/quantitykind/MagneticFluxDensity)

- T — [`unit:T`](http://qudt.org/vocab/unit/T)

## Mass

Quantity kind: [`quantitykind:Mass`](http://qudt.org/vocab/quantitykind/Mass)

- g — [`unit:GM`](http://qudt.org/vocab/unit/GM)
- mg — [`unit:MilliGM`](http://qudt.org/vocab/unit/MilliGM)
- µg — [`unit:MicroGM`](http://qudt.org/vocab/unit/MicroGM)

## Mass fraction

Quantity kind: [`quantitykind:MassFraction`](http://qudt.org/vocab/quantitykind/MassFraction)

(planned for next release)

- wt.% — [`unit:PERCENT`](http://qudt.org/vocab/unit/PERCENT)

## Mass loading

Quantity kind: [`quantitykind:MassPerArea`](http://qudt.org/vocab/quantitykind/MassPerArea)

(planned for next release)

- g/cm2 — [`unit:GM-PER-CentiM2`](http://qudt.org/vocab/unit/GM-PER-CentiM2)
- mg/cm2 — [`unit:MilliGM-PER-CentiM2`](http://qudt.org/vocab/unit/MilliGM-PER-CentiM2)

## Mass of molecule

Quantity kind: [`quantitykind:MolecularMass`](http://qudt.org/vocab/quantitykind/MolecularMass)

> QUDT note: D here means dalton (symbol Da, `unit:DA`), not debye.

- D — [`unit:DA`](http://qudt.org/vocab/unit/DA)
- kD — no exact QUDT unit

## Molar Conductivity

Quantity kind: [`quantitykind:MolarConductivity`](http://qudt.org/vocab/quantitykind/MolarConductivity)

(planned for next release)

- S cm2/mol — no exact QUDT unit

## Molar Entropy

Quantity kind: [`quantitykind:MolarEntropy`](http://qudt.org/vocab/quantitykind/MolarEntropy)

(available from LabIMotion 2.3.0)

- J/(mol*K) — [`unit:J-PER-MOL-K`](http://qudt.org/vocab/unit/J-PER-MOL-K)

## Molecular weight

Quantity kind: [`quantitykind:MolarMass`](http://qudt.org/vocab/quantitykind/MolarMass)

- g/mol — [`unit:GM-PER-MOL`](http://qudt.org/vocab/unit/GM-PER-MOL)

## Percentage

Quantity kind: [`quantitykind:DimensionlessRatio`](http://qudt.org/vocab/quantitykind/DimensionlessRatio)

- % — [`unit:PERCENT`](http://qudt.org/vocab/unit/PERCENT)

## Pressure

Quantity kind: [`quantitykind:Pressure`](http://qudt.org/vocab/quantitykind/Pressure)

- atm — [`unit:ATM`](http://qudt.org/vocab/unit/ATM)
- Pa — [`unit:PA`](http://qudt.org/vocab/unit/PA)
- kPa (available from LabIMotion 2.1.0) — [`unit:KiloPA`](http://qudt.org/vocab/unit/KiloPA)
- hPa (available from LabIMotion 2.1.0) — [`unit:HectoPA`](http://qudt.org/vocab/unit/HectoPA)
- Torr — [`unit:TORR`](http://qudt.org/vocab/unit/TORR)
- bar (available from LabIMotion 2.1.0) — [`unit:BAR`](http://qudt.org/vocab/unit/BAR)
- mbar (available from LabIMotion 2.1.0) — [`unit:MilliBAR`](http://qudt.org/vocab/unit/MilliBAR)

## Process rate

(available from LabIMotion 2.3.0)

- 1/s — [`unit:PER-SEC`](http://qudt.org/vocab/unit/PER-SEC)
- 1/min — [`unit:PER-MIN`](http://qudt.org/vocab/unit/PER-MIN)
- 1/h — [`unit:PER-HR`](http://qudt.org/vocab/unit/PER-HR)

## Power

Quantity kind: [`quantitykind:Power`](http://qudt.org/vocab/quantitykind/Power)

(available from LabIMotion 2.1.0)

- W — [`unit:W`](http://qudt.org/vocab/unit/W)

## Rate constant

Quantity kind: [`quantitykind:SecondOrderReactionRateConstant`](http://qudt.org/vocab/quantitykind/SecondOrderReactionRateConstant)

> QUDT note: M here means mol/L, so 1/(M*s) is L/(mol*s).

(available from LabIMotion 2.3.0)

- 1/(M*s) — [`unit:L-PER-MOL-SEC`](http://qudt.org/vocab/unit/L-PER-MOL-SEC)

## Reaction rate

- mol/Lmin — no exact QUDT unit
- mol/Ls — no exact QUDT unit

## Scan rate

Quantity kind: [`quantitykind:RateOfRiseOfVoltage`](http://qudt.org/vocab/quantitykind/RateOfRiseOfVoltage)

(available from LabIMotion 2.0.0)

- mV/s — no exact QUDT unit
- V/s — [`unit:V-PER-SEC`](http://qudt.org/vocab/unit/V-PER-SEC)

## Specific Current

(available from LabIMotion 2.0.0)

- mA/g — no exact QUDT unit
- A/g — [`unit:A-PER-GM`](http://qudt.org/vocab/unit/A-PER-GM)
- mA/cm2 — no exact QUDT unit
- A/cm2 — [`unit:A-PER-CentiM2`](http://qudt.org/vocab/unit/A-PER-CentiM2)

## Specific Electrical Capacity

Quantity kind: [`quantitykind:SpecificElectricCharge`](http://qudt.org/vocab/quantitykind/SpecificElectricCharge)

(available from LabIMotion 2.0.0)

- mAh/g — [`unit:MilliA-HR-PER-GM`](http://qudt.org/vocab/unit/MilliA-HR-PER-GM)
- Ah/g — no exact QUDT unit

## Specific Surface Area 

Quantity kind: [`quantitykind:SpecificSurfaceArea`](http://qudt.org/vocab/quantitykind/SpecificSurfaceArea)

(available from LabIMotion 2.0.0)

- m2/g — [`unit:M2-PER-GM`](http://qudt.org/vocab/unit/M2-PER-GM)

## Specific Volume

Quantity kind: [`quantitykind:SpecificVolume`](http://qudt.org/vocab/quantitykind/SpecificVolume)

- cm<sup>3</sup>/g — [`unit:CentiM3-PER-GM`](http://qudt.org/vocab/unit/CentiM3-PER-GM)

## Speed

Quantity kind: [`quantitykind:Speed`](http://qudt.org/vocab/quantitykind/Speed)

- cm/s — [`unit:CentiM-PER-SEC`](http://qudt.org/vocab/unit/CentiM-PER-SEC)
- mm/s — [`unit:MilliM-PER-SEC`](http://qudt.org/vocab/unit/MilliM-PER-SEC)
- µm/min — [`unit:MicroM-PER-MIN`](http://qudt.org/vocab/unit/MicroM-PER-MIN)
- nm/min — no exact QUDT unit
- cm/h — [`unit:CentiM-PER-HR`](http://qudt.org/vocab/unit/CentiM-PER-HR)
- mm/h — [`unit:MilliM-PER-HR`](http://qudt.org/vocab/unit/MilliM-PER-HR)

## Subatomic length

Quantity kind: [`quantitykind:Length`](http://qudt.org/vocab/quantitykind/Length)

- µm — [`unit:MicroM`](http://qudt.org/vocab/unit/MicroM)
- nm — [`unit:NanoM`](http://qudt.org/vocab/unit/NanoM)
- pm — [`unit:PicoM`](http://qudt.org/vocab/unit/PicoM)

## Surface

Quantity kind: [`quantitykind:Area`](http://qudt.org/vocab/quantitykind/Area)

> QUDT note: A<sup>2</sup> here means Å<sup>2</sup> (square ångström). QUDT has no square ångström unit.

- A<sup>2</sup> — no exact QUDT unit
- µm<sup>2</sup> — [`unit:MicroM2`](http://qudt.org/vocab/unit/MicroM2)
- mm<sup>2</sup> — [`unit:MilliM2`](http://qudt.org/vocab/unit/MilliM2)
- cm<sup>2</sup> — [`unit:CentiM2`](http://qudt.org/vocab/unit/CentiM2)

## Temperature

Quantity kind: [`quantitykind:Temperature`](http://qudt.org/vocab/quantitykind/Temperature)

- °C — [`unit:DEG_C`](http://qudt.org/vocab/unit/DEG_C)
- °F — [`unit:DEG_F`](http://qudt.org/vocab/unit/DEG_F)
- K — [`unit:K`](http://qudt.org/vocab/unit/K)

## Tensile force

Quantity kind: [`quantitykind:Force`](http://qudt.org/vocab/quantitykind/Force)

(planned for next release)

- N — [`unit:N`](http://qudt.org/vocab/unit/N)
- kN — [`unit:KiloN`](http://qudt.org/vocab/unit/KiloN)
- mN — [`unit:MilliN`](http://qudt.org/vocab/unit/MilliN)

## Tensile stress

Quantity kind: [`quantitykind:Stress`](http://qudt.org/vocab/quantitykind/Stress)

(planned for next release)

- N/cm2 — [`unit:N-PER-CentiM2`](http://qudt.org/vocab/unit/N-PER-CentiM2)
- N/mm2 — [`unit:N-PER-MilliM2`](http://qudt.org/vocab/unit/N-PER-MilliM2)

## Turnover number

> QUDT note: 1/m here means per minute (`unit:PER-MIN`), not per metre.

- 1/s — [`unit:PER-SEC`](http://qudt.org/vocab/unit/PER-SEC)
- 1/m — [`unit:PER-MIN`](http://qudt.org/vocab/unit/PER-MIN)

## (Dynamic) Viscosity

Quantity kind: [`quantitykind:DynamicViscosity`](http://qudt.org/vocab/quantitykind/DynamicViscosity)

- Pas — [`unit:PA-SEC`](http://qudt.org/vocab/unit/PA-SEC)
- mPas — [`unit:MilliPA-SEC`](http://qudt.org/vocab/unit/MilliPA-SEC)

## (Kinematic) Viscosity

Quantity kind: [`quantitykind:KinematicViscosity`](http://qudt.org/vocab/quantitykind/KinematicViscosity)

- m<sup>2</sup>/s — [`unit:M2-PER-SEC`](http://qudt.org/vocab/unit/M2-PER-SEC)

## Voltage

Quantity kind: [`quantitykind:Voltage`](http://qudt.org/vocab/quantitykind/Voltage)

- mV — [`unit:MilliV`](http://qudt.org/vocab/unit/MilliV)
- V — [`unit:V`](http://qudt.org/vocab/unit/V)

## Volume fraction

Quantity kind: [`quantitykind:VolumeFraction`](http://qudt.org/vocab/quantitykind/VolumeFraction)

(planned for next release)

- vol.% — [`unit:PERCENT`](http://qudt.org/vocab/unit/PERCENT)

## Volumes (Litre-based)

Quantity kind: [`quantitykind:Volume`](http://qudt.org/vocab/quantitykind/Volume)

- l — [`unit:L`](http://qudt.org/vocab/unit/L)
- ml — [`unit:MilliL`](http://qudt.org/vocab/unit/MilliL)
- µl — [`unit:MicroL`](http://qudt.org/vocab/unit/MicroL)
- nl — [`unit:NanoL`](http://qudt.org/vocab/unit/NanoL)

## Volumes (Metric-based)

Quantity kind: [`quantitykind:Volume`](http://qudt.org/vocab/quantitykind/Volume)

(available from LabIMotion 2.1.0)

- cm³ — [`unit:CentiM3`](http://qudt.org/vocab/unit/CentiM3)
- mm³ — [`unit:MilliM3`](http://qudt.org/vocab/unit/MilliM3)
- m³ — [`unit:M3`](http://qudt.org/vocab/unit/M3)
