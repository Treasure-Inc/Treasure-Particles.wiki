# Edit Variable
> **variable ...**

1. Write the name of the variable which you wanna update.
2. Insert operator like `=`, `+=`, `-=`, `*=` etc.
3. Then write the equation you'd like

* Supported functions
  * Trigonometric functions: `sin(x)`, `cos(x)`, `tan(x)`, `cot(x)`, `sec(x)`, `cosec(x)`, `asin(x)`, `acos(x)`
  * Square Root: `sqrt(x)`
  * Power: `^`
  * [atan2](https://en.wikipedia.org/wiki/Atan2): `atan(x,y)`, 
  * Absolute value: `abs(x)`
  * Others: `*`, `/`, `+`, `-`, `% (remainder)`

* Examples
  * `variable r=2*{PI}*{i}/32`
  * `variable x=cos({r})`
  * `variable y=sin({r})`
  * `variable z=sqrt({x}^2 + 5*{x} - 3) % abs({x})`