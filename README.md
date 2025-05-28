# RealRandomGenerator

> [!WARNING]
> Unsafe implementation of random, but it's not time-based!
> Please don't use this until **Release 2.0** comes out

**This C++ lib help to easy generate random integer based on system random and time**

**You call this lib using:** **```generateRealRandomInt<type>(Minimum, Maximum)```**



**Example usage:** 
```
#include <iostream>
#include "realRandomGenerator.hpp"

int main() {
  std::cout << "Random generated digit: " << generateRealRandomInt<int>(1, 100);
}
```
