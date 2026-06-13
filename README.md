# ⏳ Countdown Timer — C Program

A simple countdown timer written in C that counts down from 10 to 0 and prints **"HAPPY NEW YEAR!"** at the end. Demonstrates `for` loops, optional sleep delays, and cross-platform compatibility.

---

## 📁 File Structure

```
countdown-timer/
├── main.c        # Source code (countdown logic)
├── main.exe      # Compiled executable (Windows)
└── README.md     # Project documentation
```

---

## 🔢 How It Works

| Step | What Happens |
|------|--------------|
| Initialize | `i = 10` |
| Condition | Loop runs while `i >= 0` |
| Update | `i--` (decrements by 1 each iteration) |
| Output | Prints each number on a new line |
| End | Prints `"HAPPY NEW YEAR!"` after the loop |

---

## ⚙️ Compile & Run

### Windows
```bash
gcc main.c -o main.exe
main.exe
```

### Linux / Mac
```bash
gcc main.c -o main
./main
```

---

## 🕐 Adding a Delay (Optional)

To make the countdown tick once per second, uncomment the appropriate sleep line inside the `for` loop in `main.c`:

```c
// Windows
Sleep(1000);      // milliseconds → 1 second

// Linux / Mac
sleep(1);         // seconds → 1 second
```

> **Note:** `Sleep()` requires `#include <windows.h>` and `sleep()` requires `#include <unistd.h>`. Both headers are already included in the source file.

---

## 🖥️ Sample Output

```
10
9
8
7
6
5
4
3
2
1
0
HAPPY NEW YEAR!
```

---

## 👩‍💻 Author

**Makkena Vennela**  
B.Tech — Artificial Intelligence & Data Science  
PACE Institute of Technology & Sciences
