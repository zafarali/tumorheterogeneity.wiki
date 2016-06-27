As described here: https://github.com/zafarali/tumorheterogeneity/issues/11 many simulations will be run this week including analysis.

Naming scheme for the compiled files goes according to `S_T_D.exe` where `S,T,D = {0,1}` and represent `S= selection`, `T= turnover`, `D=death`. Turnover is also understood to be `T=surface_death` which makes the interpretation of things easier.

Example:

`0_1_0.exe` represents a selection value of 0, with turnover on and death switched off.


Each works the following way:

To change `S` change line 74:
```c++
const float driver_adv=0.05 ; // 5% 
```
To change `T` uncomment line 62:
```c++
//#define DEATH_ON_SURFACE ; // if defined then cells die on surface only upon treatment, if not then cells die also in the volume
```
as defined by the paper. When `DEATH_ON_SURFACE` is defined (T=1 surface death on) we interpret it as turnover off.

To change `D` change line 67:
```c++
const float death0=0.95, growth0=1.0 ;   // before treatment d-0.95 is default
```

When `D=0` it represents no death, while when `D=1` it represents `dealth0=0.95`

Note, this has been modified from the original code, line 76:
```c++
const float driver_balance=1 ; // 1==drivers decrease death, 0==drivers increase growth, intermediate values are also possible
```
was changed to (drivers increase growth)
```c++
const float driver_balance=0 ; // 1==drivers decrease death, 0==drivers increase growth, intermediate values are also possible
```