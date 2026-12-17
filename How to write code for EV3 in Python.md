# AGENTS.md: writing Python for ev3py (LEGO EV3, stock firmware)

> **Status: v0.3, 2026-12-11.** The compiler (`ev3py.compiler`) now supports everything in this guide:
> variables, expressions, control flow, f-strings, `math`, `randint`, **functions (`def`/`return`), lists, `@task`/`start()`,
> files, `rgb()`**, motors, driving, sensors, screen, sound, buttons, LED, timers, `assert`.
> Details that differ from plain Python: a function's parameter types are fixed by its first call (or by annotations
> `def f(x: float)` / defaults); a list holds at most 127 elements; a function must not run in two tasks at once.
> The compiler's error messages are the source of truth.

You are writing a program that the **ev3py compiler** turns into an `.rbf` file
(LMS2012 bytecode) that runs **on the EV3 brick itself**, with no PC attached.
This is **not CPython and not MicroPython**. Only a small, statically typed subset of
Python is accepted. If you write normal Python, it will not compile.

Read the checklist in section 1 before you write any code.

---

## 1. The ten rules (read first)

1. Start every program with `from ev3 import *`.
2. The only other allowed imports are `import math`, `from math import ...`,
   `import random` / `from random import randint`, and your own modules (section 4.6).
3. **Every variable has one type forever**: `int`, `float`, `bool`, `str` or a fixed
   list of `int`/`float`. Its type is decided by the first assignment.
   Write `speed = 0.0`, not `speed = 0`, if it will ever hold a float.
4. **No classes, no dicts, no sets, no tuples, no `None`, no exceptions.**
5. **No recursion**, direct or indirect. Use loops.
6. **Lists have a fixed size and one element type.** Create them with `[0] * N`,
   `[0.0] * N` or a literal like `[1, 2, 3]`. No `append`, `pop`, slicing or negative indices.
7. `for` only works as `for i in range(...)`. Loop over a list with `range(len(lst))`.
8. Strings are for output (screen, log, files). No string methods, no slicing, no
   comparison of strings.
9. Wait with `wait(ms)`, never `time.sleep`. Never write a busy loop without `wait`.
10. Parallel work uses `@task` + `start(func)`, not `threading` or `async`.

---

## 2. What is allowed

| Feature | Notes |
|---|---|
| `int` | 32-bit signed (VM `DATA32`). Overflow wraps silently. |
| `float` | 32-bit (VM `DATAF`), about 7 significant digits. |
| `bool` | `True` / `False`, stored as `DATA8`. |
| `str` | Literals, `f"..."`, `+` concatenation, `str(x)`. Max 63 characters. |
| Arithmetic | `+ - * / // % **`, unary `-`. `/` always gives `float`. `//` and `%` on `int` give `int`. |
| Bit operations | `& \| ^` on `int`. Shifts `<< >>` are **not** supported. |
| Comparison | `== != < <= > >=`, chained (`0 < x < 10`), only on numbers and bools. |
| Logic | `and`, `or`, `not` (short-circuit). |
| Conditional expression | `a if cond else b` (both branches same type). |
| Assignment | `=`, `+= -= *= /= //= %=`. Multiple targets `a = b = 0`. |
| Control flow | `if / elif / else`, `while`, `for i in range(stop)`, `range(start, stop)`, `range(start, stop, step)` with a constant step, `break`, `continue`, `pass`. |
| Functions | `def f(a, b=1):` positional parameters, constant defaults, one return value of a fixed type (or none). Must be defined at top level, before use. Calls may use keywords: `f(1, b=2)`. |
| Globals | Top-level variables. Use `global x` inside a function to assign them (same as Python). |
| Constants | `NAME: Final = 10` or ALL_CAPS assigned once at top level are inlined. |
| Lists | `a = [0] * 10`, `a = [1.5, 2.5]`, `a[i]`, `a[i] = v`, `len(a)`. Index checked in `trace`/`full` mode. |
| Built-ins | `abs, min, max (2 args), round, int, float, str, len, print, range`. |
| `math` | `sqrt, sin, cos, tan, asin, acos, atan, atan2, exp, log, log10, floor, ceil, trunc, pi, e`. Angles in radians, like Python. |
| `random` | `randint(a, b)` (inclusive). |
| `assert cond, "text"` | Becomes a runtime check in `trace`/`full` mode (shows error screen); removed in `release`. |
| Tasks | `@task` decorated functions without parameters, started with `start(f)`. |

`print(...)` writes one line to the EV3 screen (scrolling) and to the ev3py log.

---

## 3. What is forbidden (compile error)

| Do not use | Why | Use instead |
|---|---|---|
| `class` | VM has no objects | Separate variables or parallel lists |
| `dict`, `set`, `tuple`, `{...}` | No such VM types | Fixed lists, separate variables |
| `try / except / finally / raise` | VM has no exceptions | Check values with `if`; use `assert` for debug checks |
| `with` | No context managers | Call functions directly |
| Recursion (direct or indirect) | VM subroutines are not reentrant | `while` loop with explicit counters |
| `yield`, generators, `async`, `await` | Not supported by VM | `@task` + `start()` |
| `lambda`, nested `def`, closures | No function values | Top-level `def` |
| `*args`, `**kwargs`, keyword-only params, keywords in calls of the built-in API (`wait(ms=5)`) | Fixed call layout | Positional arguments (keywords work for your own `def`) |
| List/dict/set comprehensions | Dynamic size | `[0] * N` then a `for` loop |
| `append, pop, insert, remove, sort`, slicing `a[1:3]`, `a[-1]` | Lists have fixed size | Keep your own length counter; use `a[len(a) - 1]` |
| `for x in some_list`, `for ch in text`, `enumerate`, `zip` | Only `range` loops | `for i in range(len(a)):` |
| Changing a variable's type | Each variable has one VM slot type | Use a new variable, or `float(...)` / `int(...)` |
| `None`, functions that sometimes return a value | No null type | Return a sentinel like `-1` |
| Returning several values (`return a, b`) | No tuples | Write results into global variables or a list |
| String methods, `in`, `==` on strings, indexing strings | Strings are output-only | Compare numbers or constants |
| `input()`, `open()`, `os`, `sys`, `time`, `threading`, any other import except your own modules | Not on the brick | ev3 API: buttons, `file_*`, `wait`, `@task` |
| `global` vars created inside functions | All globals are allocated at compile time | Assign the global once at top level first |
| `while ... else`, `for ... else`, `match`, walrus `:=`, `del`, `is`, `<< >>`, `@` | Not implemented | Plain `if` / `while` |
| `exec`, `eval`, `getattr`, `type()`, `isinstance` | No runtime type info | Not needed: types are static |

When you are unsure whether something is allowed, assume it is **not** and use the
simplest construct from section 2.

---

## 4. API reference (`from ev3 import *`)

Ports: sensors `1`–`4` (a literal or an ALL_CAPS constant, e.g. `COLOR_PORT = 3`), motors `motor_a` … `motor_d`.
Power and speed are percent `-100 … 100`. Time is milliseconds unless the name says seconds.
Functions that move something **block until done** unless their name ends in `_on`/`on`.

### 4.1 Motors (`motor_a`, `motor_b`, `motor_c`, `motor_d`)

| Function | Meaning |
|---|---|
| `m.on(power)` | Run with constant power until stopped. |
| `m.on_speed(speed)` | Run with regulated speed. |
| `m.on_for_degrees(speed, degrees, stop=BRAKE)` | Turn by degrees, wait until done. |
| `m.on_for_rotations(speed, rotations, stop=BRAKE)` | Turn by rotations (float). |
| `m.on_for_seconds(speed, seconds, stop=BRAKE)` | Run for a time. |
| `m.stop(mode=BRAKE)` | `BRAKE`, `COAST` or `HOLD`. |
| `m.position()` | Encoder degrees (`int`). |
| `m.reset_position()` | Set encoder to 0. |
| `m.speed()` | Current speed in percent (`int`). |
| `m.is_running()` | `bool`. |

### 4.2 Driving with two motors

| Function | Meaning |
|---|---|
| `drive_motors(motor_b, motor_c)` | Choose left/right motor (default B, C). |
| `steer_on(steering, speed)` | Steering `-100` (spin left) … `0` (straight) … `100`. |
| `steer_for_degrees(steering, speed, degrees)` | Blocks. |
| `steer_for_seconds(steering, speed, seconds)` | Blocks. |
| `tank_on(left_speed, right_speed)` | Independent speeds. |
| `tank_for_degrees(left_speed, right_speed, degrees)` | Blocks. |
| `drive_stop(mode=BRAKE)` | Stop both motors. |

### 4.3 Sensors (argument = port `1`–`4`)

| Function | Returns |
|---|---|
| `color_sensor(port)` | Color constant (`int`). |
| `reflected_light(port)` | 0–100. |
| `ambient_light(port)` | 0–100. |
| `rgb(port)` | List of 3 `int` (0–1020). Assign to a new variable: `c = rgb(3)`. |
| `gyro_angle(port)` | Degrees (`int`). |
| `gyro_rate(port)` | Degrees per second. |
| `gyro_reset(port)` | Sets angle to 0. |
| `distance_cm(port)` | Ultrasonic distance (`float`). |
| `touch_pressed(port)` | `bool`. |
| `ir_proximity(port)` | 0–100. |
| `ir_remote(port, channel)` | Button code (`int`). |
| `nxt_light(port)`, `nxt_sound(port)`, `nxt_touch(port)`, `nxt_ultrasonic(port)` | NXT sensors. |
| `ht_color(port)` | HiTechnic NXT Color Sensor (V1/V2, I2C): color number 0–17 (`int`). |
| `ht_red(port)`, `ht_green(port)`, `ht_blue(port)` | HiTechnic: one channel 0–255 (`int`). |
| `ht_rgb(port)` | HiTechnic: list of 3 `int` (0–255). Assign to a new variable: `c = ht_rgb(2)`. |
| `ht_raw(port)` | HiTechnic V2: list of 4 `int` (raw R, G, B, white, 16 bit). Call `ht_mode(port, HT_RAW)` first. |
| `ht_mode(port, mode)` | HiTechnic: `HT_ACTIVE` (default, own LED), `HT_PASSIVE` (ambient light), `HT_RAW`, `HT_50HZ`, `HT_60HZ` (V2 mains-light filter). |
| `sensor_raw(port, type, mode)` | Any sensor/mode as `float` (SI value). |

Color constants: `NO_COLOR, BLACK, BLUE, GREEN, YELLOW, RED, WHITE, BROWN`.

### 4.4 Screen (178 × 128 px, origin top left)

| Function | Meaning |
|---|---|
| `print(...)` | Scrolling text line (also logged). |
| `screen_clear()` | Clear. |
| `screen_text(x, y, text)` | Text at a position. |
| `screen_line(x1, y1, x2, y2)` | Line. |
| `screen_circle(x, y, r, fill=False)` | Circle. |
| `screen_rect(x, y, w, h, fill=False)` | Rectangle. |
| `screen_image(file, x, y)` | `.rgf` image from the brick. |

### 4.5 Sound, buttons, LED, time, battery, files, program

| Function | Meaning |
|---|---|
| `beep()` | Short beep. |
| `tone(freq_hz, duration_ms, volume=50)` | Blocks until done. |
| `play_file(name, volume=50)` | `.rsf` file. |
| `button_pressed(button)` | `bool`. Buttons: `UP, DOWN, LEFT, RIGHT, CENTER, BACK`. |
| `wait_for_button(button)` | Blocks. |
| `checkpoint(name="", stop_motors=True)` | Pauses the program here until the studio sends "Continue" or CENTER is pressed. `name` is a text constant shown in the studio, the variables are frozen for inspection. Brakes all motors first unless `stop_motors` is `False` (positional: `checkpoint("x", False)`). Only the code that reaches it waits, tasks go on. |
| `led(color, mode=STEADY)` | Colors `LED_OFF, LED_GREEN, LED_RED, LED_ORANGE`; modes `STEADY, FLASH, PULSE`. |
| `wait(ms)` | Pause this task. |
| `time_ms()` | Milliseconds since program start. |
| `timer_reset(n)`, `timer_ms(n)` | Timers `0`–`7`. |
| `battery_voltage()`, `battery_percent()` | `float`, `int`. |
| `file_write(name, value)`, `file_append(name, value)` | One line per call (number or string). |
| `file_read_number(name, line)` | `float`, `line` starts at 0. |
| `file_delete(name)` | |
| `start(task_func)` | Start a `@task` function in parallel. |
| `stop_program()` | End the whole program. |

---

### 4.6 Own modules and blocks

A **module** is a second `.py` file that holds reusable code; a **block** is one function in
it, with parameters. Use them to keep programs short and to test parts on their own.

```python
# modules/moves.py  (a module: only imports, def, @task and variables at the top level)
from ev3 import *

WHEEL_DEGREES_PER_CM = 20

def degrees_for_cm(cm: int) -> int:
    """How many wheel degrees are needed to drive cm centimetres."""
    return cm * WHEEL_DEGREES_PER_CM

def forward_cm(cm: int, power: int = 40):
    """Drive straight forward by cm centimetres."""
    drive_motors(motor_b, motor_c)
    steer_for_degrees(0, power, degrees_for_cm(cm))
    drive_stop(BRAKE)

def test_degrees_for_cm():          # a test: runs on the simulator, no robot needed
    assert degrees_for_cm(10) == 200
```

```python
# program.py
from ev3 import *
from moves import forward_cm        # or: import moves   (then moves.forward_cm(20))

forward_cm(20)                      # default power
forward_cm(20, power=60)            # parameters can be given by name
```

Rules:

- `import name`, `import name as alias` and `from name import a, b` (or `*`) find `name.py` in
  the program's folder, in a `modules/` folder next to it, in the studio's `modules/` folder and
  in the folders of `$EV3PY_PATH` / `ev3py ... -I DIR`. Packages, dotted and relative imports
  do not exist.
- A module may only contain imports, `def`, `@task` and variable/constant/list assignments
  (E502): nothing runs "at import time". Start it with `from ev3 import *`.
- Names do not collide: every module name is kept apart internally (`speed` in `moves.py`
  is not `speed` in the program). A module's global variables are shared by everybody who imports
  it (there is one copy). Read them as `moves.counter`; to change one, write a function in the
  module that uses `global`. Assigning an imported name is an error (E505).
- Only code the program really uses is compiled, so a large module costs nothing. Annotate parameters (`cm: int`) so a block is checked
  even when nothing calls it yet.
- Errors in a module are reported with the module's own file name, line and column.
  Runtime error line numbers on the brick count the program first and the modules after it
  (the studio and `ev3py` translate them back to `file:line`).
- Keyword arguments work for your own `def` functions (`f(1, power=60)`), not for the built-in API.


---

## 5. Examples

### Good

```python
from ev3 import *

BLACK_LIMIT = 20
drive_motors(motor_b, motor_c)

steer_on(0, 40)
while reflected_light(3) > BLACK_LIMIT:
    wait(10)
drive_stop()
beep()
```

```python
from ev3 import *
import math

samples = [0.0] * 20          # fixed size, float elements
count = 0

def average(n):
    total = 0.0
    for i in range(n):
        total += samples[i]
    return total / n

while count < len(samples):
    samples[count] = distance_cm(4)
    count += 1
    wait(50)

print(f"avg {average(count):.1f} cm")
print(f"sqrt {math.sqrt(2.0):.3f}")
```

```python
from ev3 import *

running = True

@task
def blink():
    while running:
        led(LED_GREEN)
        wait(300)
        led(LED_OFF)
        wait(300)

start(blink)
motor_a.on_for_rotations(50, 3.0)
running = False
```

### Bad, and the fix

```python
speed = 0           # int
speed = speed + 0.5 # ERROR E201: type changes to float
```
Fix: `speed = 0.0`.

```python
def fact(n):
    return 1 if n <= 1 else n * fact(n - 1)   # ERROR E301: recursion
```
Fix: a `for` loop with an accumulator.

```python
values = []
values.append(distance_cm(4))   # ERROR E110: lists have a fixed size
```
Fix: `values = [0.0] * 10` and an index counter.

```python
try:
    d = 100 / x                  # ERROR E101: try/except is not supported
except ZeroDivisionError:
    d = 0
```
Fix: `d = 100 / x if x != 0 else 0.0`.

```python
robot = {"left": motor_b}        # ERROR E102: dict is not supported
class Robot: ...                 # ERROR E103: class is not supported
import time; time.sleep(1)       # ERROR E104: import 'time' is not allowed, use wait(1000)
for v in values: ...             # ERROR E111: use 'for i in range(len(values))'
x, y = 1, 2                      # ERROR E105: tuples are not supported
```

---

## 6. Errors and debugging

Compiler messages show file, line, column, a caret and the reason:

```
program.py:12:9: error E201: 'speed' was int, now float
    speed = speed + 0.5
            ^
```

| Code | Meaning |
|---|---|
| E001 | Syntax error |
| E002 | Unknown name |
| E003 | Missing `from ev3 import *` |
| E004 | Variable used before it is assigned |
| E101 | `try/except` not supported |
| E102 | `dict`/`set` not supported |
| E103 | `class` not supported |
| E104 | Import not allowed |
| E105 | Tuple / multiple assignment not supported |
| E106 | Other unsupported Python (`with`, `lambda`, `None`, `is`, ...) |
| E110 | List size is fixed |
| E111 | Only `for ... in range()` |
| E112 | `range()` step must be a non-zero constant |
| E113 | `break`/`continue` outside a loop |
| E201 | Variable changes type |
| E202 | Wrong argument / operand type |
| E203 | Wrong number of arguments |
| E204 | Unknown function or method |
| E205 | Function returns no value |
| E206 | String longer than 63 characters |
| E207 | Unsupported format spec in f-string |
| E208 | Constant cannot be changed |
| E209 | Number does not fit in 32 bits |
| E210 | Operator not allowed for these types |
| E211 | Value must be a constant (e.g. sensor port) |
| E212 | Keyword arguments not supported |
| E213 | Built-in name cannot be assigned |
| E301 | Recursion not allowed |
| E401 | Invalid port |
| E402 | Constant argument out of range |
| E403 | `drive_motors()` needs two different motors |
| E114 | List used as a value (only `a[i]`, `len(a)` or a new list allowed) |
| E115 | Constant list index out of range |
| E116 | Lists can only be created at top level |
| E117 | `rgb()` must be assigned to a variable |
| E118 | List size must be 1..127 |
| E119 | Name already defined |
| E121 | Task cannot be called; use `start()` |
| E122 | `start()` needs a `@task` function |
| E123 | Tasks take no parameters and return nothing |
| E125 | The function has no parameter with that name |
| E126 | Parameter given twice (positional and by keyword) |
| E127 | A required parameter is missing in a call with keywords |
| E501 | Module not found |
| E502 | Module contains code that would run at import time (only imports, `def`, `@task`, variables allowed) |
| E503 | Module has no such name |
| E504 | Circular import |
| E505 | Imported name cannot be assigned or redefined |
| E506 | Import form not supported (dotted, relative, mixed with `math`) |
| E124 | `return` outside a function |
| E900 | Not implemented in this compiler version yet |
| W104 | Warning: task is never started |
| W105 | Warning: function used from more than one task |
| W101 | Warning: loop without `wait()` |
| W102 | Warning: `drive_motors()` inside a loop |
| W103 | Warning: `randint` range beyond -32768..32767 |

Runtime checks (`--mode trace` or `full`) stop the motors, beep, and show on the EV3 screen,
for example:

```
Error line 14:
division by zero
```

Runtime reasons: division by zero, list index out of range, sensor missing or wrong type,
motor missing, motor stalled, line hangs longer than timeout, low battery, failed `assert`.


### Execution log (`--mode full`)

In `full` mode the program also writes a step log on the EV3 (files `log0.txt` and `log1.txt` in the program's folder,
a ring of about 600 to 1200 lines): time, source line, every variable and list element that changes, motor commands,
sensor reads, and the tacho counts of motors A..D before every statement. A runtime error is logged too.
The studio fetches the log when the program ends (or on "Fetch log from EV3"), saves CSV and text, and replays it
step by step. It is slower than `trace`; use it to find out what happened, not for timing-critical runs.
Limits: code inside `@task` functions is not logged; strings are not logged; floats keep three decimals.

### Which mode to use

The studio monitor reads the program's global variables directly from the brick's memory, so live variables are visible in ALL modes, `release` included. `release` only drops current-line tracking and the runtime checks (fastest), `trace` adds per-line tracking, `full` adds the step log. For timing-sensitive programs (calibration, fast sensor loops, line following) recommend `release`.

---

## 7. Checklist before you hand over code

- [ ] First line `from ev3 import *`; only `math`/`random` and your own modules imported besides it.
- [ ] Code worth reusing lives in a module as a `def` with typed parameters, and has a `test_...` function.
- [ ] No `class`, `dict`, `set`, `tuple`, `None`, `try`, `with`, `lambda`, `yield`, `async`.
- [ ] No recursion; every function defined at top level before it is used.
- [ ] Every variable keeps one type; float variables start as `0.0`.
- [ ] Lists created with fixed size; loops use `range`.
- [ ] Every waiting loop contains `wait(...)`.
- [ ] Sensor ports are `1`–`4`, motors are `motor_a`–`motor_d` and match the robot.
- [ ] Program ends by itself or has a way to stop (button / `stop_program()`).
