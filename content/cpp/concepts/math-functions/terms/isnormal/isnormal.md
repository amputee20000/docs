# isnormal()

The `isnormal()` function in C++ determines whether a floating-point value is a *normal* number.  
A normal number is any finite floating-point value that has a non-zero exponent (i.e., it is not zero, subnormal, infinity, or NaN).

Normal numbers have full precision for their type and are commonly used in numerical algorithms, whereas subnormal numbers may cause slowdowns or inaccuracies.

---

## Syntax

```cpp
#include <cmath>

bool std::isnormal(float x);
bool std::isnormal(double x);
bool std::isnormal(long double x);
```

## Example

```cpp
#include <iostream>
#include <cmath>
#include <limits>

int main() {
    double a = 3.14;
    double b = 0.0;
    double c = std::numeric_limits<double>::infinity();

    std::cout << std::boolalpha;
    std::cout << "isnormal(a): " << std::isnormal(a) << "\n";  // true
    std::cout << "isnormal(b): " << std::isnormal(b) << "\n";  // false
    std::cout << "isnormal(c): " << std::isnormal(c) << "\n";  // false

    return 0;


```

## Codebyte Example 

```cpp
#include <iostream>
#include <cmath>

int main() {
    double value = 5.5;
    std::cout << std::boolalpha;
    std::cout << "isnormal(value): " << std::isnormal(value) << "\n";
}

```
