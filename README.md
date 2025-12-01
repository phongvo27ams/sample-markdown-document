# Lorem ipsum dolor sit amet

## Vivamus venenatis

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus venenatis euismod urna, at convallis erat efficitur in. Sed euismod, nunc vel tincidunt facilisis, justo erat facilisis libero, a tincidunt nisl nunc et ligula.

> Nullam non felis nec erat cursus fermentum.

- Maecenas sit amet urna porta:
  - Maximus purus acre
    - Donec vel sapien augue
    - Convallis tincidun
  - Vulputate nisi
  - Quisque vitae ligula a libero efficitur convallis.
- Curabitur euismod, nisl at twerat erat facilisis libero, a tincidunt nisl nunc et ligula.
- Sed euismod, nunc vel tincidunt facilisis, justo erat facilisis libero, a tincidunt nisl nunc et ligula.

Maecenas sed mi `std::cout` eget `std::endl` leo bibendum pretium. Nullam nulla lacus, molestie ac urna sollicitudin, maximus congue arcu. Donec et aliquet tortor, et volutpat est:

``` C++
#include <iostream>
#include <vector>
#include <map>
#include <string>
#include <optional>
#include <memory>
#include <regex>
#include <cmath>

using std::cout;
using std::endl;

constexpr double PI = 3.141592653589793;

enum class Color { Red = 1, Green = 2, Blue = 3 };

template<typename T>
T add(T a, T b) noexcept {
    return a + b;
}

struct Point {
    double x{0.0};
    double y{0.0};
    Point() = default;
    Point(double x_, double y_) : x(x_), y(y_) {}
    double length() const { return std::hypot(x, y); }
};

class Person {
public:
    std::string name;
    int age;
    Person(std::string n, int a) : name(std::move(n)), age(a) {}
    void greet() const {
        cout << "Hello, I'm " << name << " and I'm " << age << " years old." << endl;
    }
};

// Overloaded operator for demonstration
std::ostream& operator<<(std::ostream& os, const Point& p) {
    os << "Point(" << p.x << ", " << p.y << ")";
    return os;
}

// function returning optional
std::optional<std::string> maybe_name(bool present) {
    if (present) return std::string("Alice");
    return std::nullopt;
}

int main() {
    // Single-line comment: basic output
    cout << "=== Syntax Highlight Test ===" << endl;

    /* Multi-line comment:
       This block demonstrates comments, strings, numbers, and raw literals. */

    // Strings (normal and raw)
    std::string s1 = "A regular string with escape:\nnew line";
    std::string s2 = R"(Raw string: backslashes \ and quotes " are literal.)";

    cout << s1 << endl;
    cout << s2 << endl;

    // Numbers in different formats
    int dec = 42;
    int hex = 0x2A;
    int bin = 0b101010; // C++14 binary literal
    double pi = PI;
    cout << "dec=" << dec << " hex=" << hex << " bin=" << bin << " pi=" << pi << endl;

    // Containers and range-based for
    std::vector<int> v = {1, 2, 3, 4, 5};
    for (auto n : v) {
        cout << "val=" << n << ", ";
    }
    cout << endl;

    // Lambda and auto
    auto square = [](int x) -> int { return x * x; };
    cout << "square(7)=" << square(7) << endl;

    // Templates and type deduction
    cout << "add(2.5, 3.5)=" << add(2.5, 3.5) << endl;

    // Struct/ostream
    Point p(3.0, 4.0);
    cout << p << " length=" << p.length() << endl;

    // Optional usage
    if (auto name = maybe_name(true)) {
        cout << "Maybe name: " << *name << endl;
    }

    // Smart pointers
    auto person = std::make_unique<Person>("Bob", 28);
    person->greet();

    // Regex (raw literal)
    std::regex email_re(R"((\w+)@(\w+)\.(\w+))");
    std::string test = "me@example.com";
    if (std::regex_match(test, email_re)) {
        cout << "Matches email regex" << endl;
    }

    // Exceptions
    try {
        throw std::runtime_error("sample error");
    } catch (const std::exception& ex) {
        cout << "Caught: " << ex.what() << endl;
    }

    // Using enum
    Color c = Color::Green;
    (void)c; // silence unused warning

    // Character literals
    char ch = '\n';
    cout << "Ends with newline" << ch;

    return 0;
}
```

## Phasellus vehicula ante scelerisque

Phasellus vehicula ante scelerisque, facilisis libero at:

$$
\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}
$$

Efficitur erat in hac habitasse:

$$
\Gamma(z) = \int_0^\infty t^{z-1} e^{-t} \, dt
$$

Platea dictumst:

$$
A = \begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6
\end{bmatrix}
$$

Sed euismod, nunc vel tincidunt facilisis:

$$
\begin{cases}
x + y = 7 \\
2x - y = 3
\end{cases}
$$

Justo erat facilisis libero, a tincidunt nisl nunc et ligula:

$$
\vec{F} = m \cdot \vec{a} = m \cdot \frac{d^2\vec{x}}{dt^2}
$$

Nullam non felis nec erat cursus fermentum:

$$
\theta = \arctan\left(\frac{y}{x}\right)
$$

Aecenas sit amet urna porta, vulputate nisi in:

$$
i\hbar \frac{\partial}{\partial t} \Psi(\vec{r}, t)
= \left( -\frac{\hbar^2}{2m} \nabla^2 + V(\vec{r}) \right) \Psi(\vec{r}, t)
$$

Consequat quamue vitae ligula a libero efficitur convallis:

$$
\rho \left(
\frac{\partial \vec{u}}{\partial t}
+ (\vec{u} \cdot \nabla)\vec{u}
\right)
=
-\nabla p
+ \mu \nabla^2 \vec{u}
+ \vec{f}
$$

Curabitur euismod, nisl at convallis tincidunt:

$$
\mathcal{F}\{f(t)\}(\omega)
= \int_{-\infty}^{\infty} f(t) e^{-i\omega t}\, dt
$$

Nunc vel tincidunt facilisis:

$$
G_{\mu\nu} + \Lambda g_{\mu\nu}
= \frac{8\pi G}{c^4} T_{\mu\nu}
$$

Mauris consectetur dictum:

$$
\oint_{\partial S} \vec{F} \cdot d\vec{r}
= \iint_{S} (\nabla \times \vec{F}) \cdot d\vec{S}
$$

Tempus dignissim ertiam consectetur:

$$
\int_{-\infty}^{\infty} e^{-x^2} \, dx
= \sqrt{\pi}
$$

Sodales iaculis:

$$
f(x) = \sum_{i=1}^{n} c_i x_i
$$

Fusce vel:

$$
\sum_{i=1}^{n} a_{ij} x_i \le b_j,\quad j = 1,\dots,m \\
x_i \ge 0,\quad i = 1,\dots,n
$$

Ut a elit justo:

$$
\mathcal{L}(x,\lambda) = f(x) + \sum_{i=1}^{m} \lambda_i g_i(x)
$$

Donec enim tortor:

$$
|A_1 \cup A_2 \cup \dots \cup A_n| = \sum |A_i| - \sum |A_i \cap A_j| + \sum |A_i \cap A_j \cap A_k| - \dots + (-1)^{n+1} |A_1 \cap \dots \cap A_n|
$$

$$
A = [a_{ij}], \quad a_{ij} = 
\begin{cases} 
1 & \text{if } (v_i,v_j) \in E \\ 
0 & \text{otherwise} 
\end{cases}
$$

$$
F_n = \frac{\phi^n - \psi^n}{\sqrt{5}}, \quad 
\phi = \frac{1+\sqrt{5}}{2}, \psi = \frac{1-\sqrt{5}}{2}
$$