Exemplified with `Temperature` but applies more generally. 

## ArithmeticCharacteristic

Assuming ArithmeticCharacteristic(`UNIFIED`, `ABSOLUTE`, `DIFFERENCE`) being a property of `Quantity`.

```
public enum ArithmeticCharacteristic {

  /** No arithmetic distinction is made between absolute or difference on quantities 
   * having UNIFIED characteristic, because the physical interpretation is agnostic 
   * to such a distinction. Eg. any quantity of unit KELVIN
   */
  UNIFIED,
  
  /** Special arithmetic rules apply to quantities having ABSOLUTE characteristic, 
   * because the physical interpretation does require to distinguish between 
   * ABSOLUTE vs. DIFFERENCE. <p>
   * eg. an absolute quantity of unit CELSIUS, where 0°C is equivalent 273.15 K
   */
  ABSOLUTE,
  
  /** Special arithmetic rules apply to quantities having ABSOLUTE characteristic, 
   * because the physical interpretation does require to distinguish between 
   * ABSOLUTE vs. DIFFERENCE. <p>
   * eg. a difference quantity of unit CELSIUS, where 0°C is equivalent 0 K
   */
  DIFFERENCE
}
```

## ArithmeticPolicy

Assuming ArithmeticPolicy(`UNIFIED_ONLY`, `ABSOLUTE_OR_DIFFERENCE`) being a property of `Unit`.

```
public enum ArithmeticPolicy{

  /** Quantities of Units with policy UNIFIED_ONLY can only have UNIFIED 
   * characteristic */
  UNIFIED_ONLY,

  /** Quantities of Units with policy ABSOLUTE_OR_DIFFERENCE can either have 
   * ABSOLUTE or DIFFERENCE characteristic */
  ABSOLUTE_OR_DIFFERENCE
}
```  

Let
* scalar ... a number or dimensionless quantity 
* A ... absolute Quantity type, exemplified with `CELSIUS`, unit `°C_abs`
* D ... difference Quantity type, exemplified with `CELSIUS`, unit `°C_dif` 
* U ... Quantity type with 'unified' arithmetic characteristics exemplified with `KELVIN` 

## Quantity Conversion (pseudo-code)

* toUnified(A) -> U ... toUnified( 0°C_abs ) = 273.15 K
* toUnified(D) -> U ... toUnified( 1°C_dif ) = 1 K

## Quantity Operations

Assuming commutativity of addition and multiplication, and let 
`X - Y === X + (-1 * Y)`

`A ± A -> A` ... 0°C_abs + 0°C_abs = 273.15°C_abs   
`A ± D -> A` ... 2°C_abs + 3°C_dif = 5°C_abs   
`D ± D -> D` ... 2°C_dif + 3°C_dif = 5°C_dif  
   
`U ± U -> U` ... 1K + 2K = 3K   
`A ± U -> U` ... 0°C_abs + 0K = 273.15K  
&nbsp;&nbsp;&nbsp;&nbsp; Note: breaks with the convention, that first operand gives the result's unit  
`D ± U -> U` ... 0°C_dif + 0K = 0K  
&nbsp;&nbsp;&nbsp;&nbsp; Note: breaks with the convention, that first operand gives the result's unit  
  
`A * scalar -> A` ... 0°C_abs * 2 = 273.15°C_abs  
`D * scalar -> D` ... 5°C_dif * 2 = 10°C_dif  
`U * scalar -> U` ... 5K * 2 = 10K  
  
`A * A -> yields unit K²` ... by converting operands to Unified = Kelvin  
`D * D -> yields unit K²` ... by converting operands to Unified = Kelvin  
`A * D -> yields unit K²` ... by converting operands to Unified = Kelvin  
  
`A * U -> yields unit K²` ... by converting operands to Unified = Kelvin  
`D * U -> yields unit K²` ... by converting operands to Unified = Kelvin  
`U * U -> yields unit K²` ... 5K * 2K = 10K²   
  
`D / D -> scalar` ... 10°C_dif / 2°C_dif = 5  
&nbsp;&nbsp;&nbsp;&nbsp; Note: same result as if by converting operands to Unified  
`U / U -> scalar` ... 10K / 2K = 5  
  
`A / A -> scalar` ... by converting operands to Unified = Kelvin  
`A / D -> scalar` ... by converting operands to Unified = Kelvin  
`D / A -> scalar` ... by converting operands to Unified = Kelvin  
`A / U -> scalar` ... by converting operands to Unified = Kelvin  
`D / U -> scalar` ... by converting operands to Unified = Kelvin  
`U / D -> scalar` ... by converting operands to Unified = Kelvin  
`U / A -> scalar` ... by converting operands to Unified = Kelvin  
  
`1 / A -> yields unit 1/K` ... by converting operand to Unified = Kelvin  
&nbsp;&nbsp;&nbsp;&nbsp; Note: is consistent with A/A, D/A and U/A  
`1 / D -> yields unit 1/K` ... by converting operand to Unified = Kelvin  
&nbsp;&nbsp;&nbsp;&nbsp; Note: needs to be consistent with A/D, D/D and U/D (which it is, I guess)  
`1 / U -> yields unit 1/K`  
  
## API Extension: Difference Operator

For convenience and usability a new difference operator (other than Quantity#subtract) is required to allow for the intended use-case of generating a DIFFERENCE quantity from 2 ABSOLUTE quantities:  
`A - A -> D` ... 5°C_abs - 4°C_abs = 1°C_dif  
&nbsp;&nbsp;&nbsp;&nbsp; Note: new API !

## Units and Characteristics

| Class | Unit                        | System Unit | Allowed Characteristic |
|--------------------------|--------------|---------|----------------------------------|
| Dimensionless | AbstractUnit.ONE        |   YES  | UNIFIED |
| ElectricCurrent | AMPERE                |   YES  | UNIFIED |
| LuminousIntensity | CANDELA             |   YES  | ??? |
| Temperature | KELVIN                    |   YES  | UNIFIED |
| Temperature | CELSIUS                   |   NO   | ABSOLUTE or DIFFERENCE |
| Mass | KILOGRAM                         |   YES  | UNIFIED |
| Length | METRE                          |   YES  | UNIFIED |
| AmountOfSubstance | MOLE                |   YES  | UNIFIED |
| Time | SECOND                           |   YES  | UNIFIED |
| Angle | RADIAN                          |   YES  | UNIFIED |
| SolidAngle | STERADIAN                  |   YES  | UNIFIED |
| Frequency | HERTZ                       |   YES  | UNIFIED |
| Force | NEWTON                          |   YES  | UNIFIED |
| Pressure | PASCAL                       |   YES  | UNIFIED |
| Energy | JOULE                          |   YES  | UNIFIED |
| Power | WATT                            |   YES  | UNIFIED |
| ElectricCharge | COULOMB                |   YES  | UNIFIED |
| ElectricPotential | VOLT                |   YES  | UNIFIED |
| ElectricCapacitance | FARAD             |   YES  | UNIFIED |
| ElectricResistance | OHM                |   YES  | UNIFIED |
| ElectricConductance | SIEMENS           |   YES  | UNIFIED |
| MagneticFlux | WEBER                    |   YES  | UNIFIED |
| MagneticFluxDensity | TESLA             |   YES  | UNIFIED |
| ElectricInductance | HENRY              |   YES  | UNIFIED |
| LuminousFlux | LUMEN                    |   YES  | ??? |
| Illuminance | LUX                       |   YES  | ??? |
| Radioactivity | BECQUEREL               |   YES  | ??? |
| RadiationDoseAbsorbed | GRAY            |   YES  | ??? |
| RadiationDoseEffective | SIEVERT        |   YES  | ??? |
| CatalyticActivity | KATAL               |   YES  | ??? |
| Speed | METRE_PER_SECOND                |   YES  | UNIFIED |
| Acceleration | METRE_PER_SQUARE_SECOND  |   YES  | UNIFIED |
| Area | SQUARE_METRE                     |   YES  | UNIFIED |
| Volume | CUBIC_METRE                    |   YES  | UNIFIED |

## API Extension: Quantity Creation

It would be desirable to extend the programming model, such that we can enforce this policy at compile-time:

1) For Unit with fixed characteristic `UNIFIED` use *only*:  
`ComparableQuantity<Q> Quantities.getQuantity(Number value, Unit<Q> unit)` ... yielding a Quantity of characteristic UNIFIED

2) For Unit with characteristic of either `ABSOLUTE` or `DIFFERENCE` use *only*:  
`ComparableQuantity<Q> Quantities.getQuantity(Number value, Unit<Q> unit, ArithmeticCharacteristic characteristic)`



