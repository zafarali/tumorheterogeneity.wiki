1_0_0:

* S: `const float driver_adv=0.01;`
* T: `//#define DEATH_ON_SURFACE ; `
* D: `const float death0=0, growth0=1.0 ;  `


1_0_d
* S: `const float driver_adv=0.01;`
* T: `//#define DEATH_ON_SURFACE ; `
* D: `const float death0=d, growth0=1.0 ;  `



1_1_d:

* S: `const float driver_adv=0.01;`
* T: `#define DEATH_ON_SURFACE ; `
* D: `const float death0=d, growth0=1.0 ;  `


There are also 10_0_0_108 which represents `driver_adv=0.1` and growth size of `1e8`