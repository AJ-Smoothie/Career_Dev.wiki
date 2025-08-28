
# 🧠 C# Crash Cheat Sheet (for a C++ Brain)

This is a quick-reference for jumping into C# (esp. for .NET MAUI) when you already know C++.

---

## 🚀 Basics
| Concept | C++ | C# |
|---------|-----|----|
| Program entry | `int main()` | `static void Main()` inside a class |
| Namespace | `namespace foo {}` | `namespace Foo {}` (PascalCase by convention) |
| Console output | `std::cout << "Hi";` | `Console.WriteLine("Hi");` |
| Input | `std::cin >> x;` | `string s = Console.ReadLine();` |

---

## 📦 Variables & Types
```csharp
int i = 10;
double d = 3.14;
string name = "Miranda";   // string = class, not primitive
bool flag = true;
var x = 42;                // type inferred (like auto in C++)
```

- **Value types** (int, double, bool, structs) live on the stack.  
- **Reference types** (string, classes, arrays) live on the heap, auto garbage collected.  

---

## 🏗️ Classes & Properties
C++:
```cpp
class Person {
  std::string name;
public:
  void setName(const std::string& n) { name = n; }
  std::string getName() const { return name; }
};
```

C#:
```csharp
class Person {
    public string Name { get; set; }   // auto property
}
```

Usage:
```csharp
var p = new Person();
p.Name = "AJ";               // setter
Console.WriteLine(p.Name);   // getter
```

---

## 🔁 Loops
```csharp
for (int i = 0; i < 5; i++) { ... }
foreach (var item in list) { ... }  // like range-for in C++11
while (condition) { ... }
do { ... } while (condition);
```

---

## 🎯 Methods
C++:
```cpp
int square(int x) { return x * x; }
```

C#:
```csharp
int Square(int x) => x * x;   // expression-bodied function
```

- Methods live **inside classes**, not free-floating like in C++.  
- `static` makes them callable without an object.  

---

## ⚡ Async/Await
Instead of threads:  
```csharp
async Task<int> FetchDataAsync() {
    await Task.Delay(1000); // non-blocking wait
    return 42;
}
```

Usage:
```csharp
int val = await FetchDataAsync();
```

Think of `await` like a `co_await` coroutine in C++20, but easier.

---

## 🔗 LINQ (Functional Style)
```csharp
int[] nums = {1,2,3,4,5};
var evens = nums.Where(n => n % 2 == 0).Select(n => n*n);
foreach (var n in evens)
    Console.WriteLine(n);
```
Like `<algorithm>` in C++ but built-in and more concise.

---

## 🆚 Key Differences vs. C++
- **No manual memory mgmt** → garbage collector cleans up.  
- **Everything is inside a class/struct** → no free functions at top level (except in modern C# 9+ top-level statements).  
- **Strings are immutable** (`string s = "hi"; s[0] = 'H'; // ❌`). Use `StringBuilder` for heavy edits.  
- **Properties** replace `get/set` boilerplate.  
- **Events/Delegates** instead of function pointers.  
- **Generics** instead of templates (`List<int>` not `std::vector<int>`).  

---

## 🛠️ Quick Map
| C++ | C# |
|-----|----|
| `std::vector<int>` | `List<int>` |
| `std::map<Key,Val>` | `Dictionary<TKey,TVal>` |
| `nullptr` | `null` |
| `#include` | `using` |
| `cout` | `Console.WriteLine` |
| `auto` | `var` |
| `enum class` | `enum` (scoped by default) |
| `friend` | (no direct equiv; use accessors/internal) |
| `RAII` | `using` with `IDisposable` |

---

## 💡 Pro Tips
- Use `var` to avoid retyping types, but keep it readable.  
- C# style = **PascalCase for methods/classes, camelCase for locals**.  
- Use `?.` null-propagation:  
  ```csharp
  string? maybe = null;
  Console.WriteLine(maybe?.Length); // prints nothing, no crash
  ```

---

👊 That’s the essentials to decode MAUI examples without getting lost.
