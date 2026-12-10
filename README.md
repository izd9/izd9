<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050816,50:0077ff,100:00d4ff&height=200&section=header&text=LonleyOnly1&fontSize=55&fontColor=ffffff&fontAlignY=38&desc=Software%20Developer%20%7C%20Systems%20Programmer&descAlignY=60&descSize=16" width="100%" />

Building software. Exploring systems. Breaking limits.

## `$ cat whoami.hpp`

```cpp
#pragma once
#include <array>
#include <string_view>

struct Developer {
    std::string_view handle   = "LonleyOnly1";
    std::string_view role     = "Software Developer & Systems Programmer";
    std::string_view building = "tools, experiments & developer utilities";

    std::array<std::string_view, 5> languages {
        "C++", "Lua", "Python", "JavaScript", "Rust"
    };
    std::array<std::string_view, 2> platforms { "Linux", "Windows" };
};

inline constexpr Developer me{};

// C++ first. Enforced at compile time.
static_assert(me.languages.front() == "C++");
```

## `$ ps -u LonleyOnly1`

```text
  PID STAT  COMMAND                DESCRIPTION
    1 Rs    always_learning        init: every other process forks from here
 1337 R<    systems_programming    low-level dev, system internals, performance
 1338 R<    reverse_engineering    binary & software analysis
 1339 R+    game_development       game scripting & tooling
 1340 Rl    automation             developer utilities & experiments
 1341 R     software_engineering   architecture & optimization
```

## `$ ls ~/toolchain`

<p>
  <img src="https://skillicons.dev/icons?i=cpp,lua,py,js,rust&theme=dark" alt="C++, Lua, Python, JavaScript, Rust" /><br />
  <img src="https://skillicons.dev/icons?i=git,github,vscode,visualstudio,linux,windows&theme=dark" alt="Git, GitHub, VS Code, Visual Studio, Linux, Windows" />
</p>

## `$ git log --stat --graph`

<p>
  <img height="165" src="./profile/stats.svg" alt="GitHub stats" />
  <img height="165" src="./profile/top-langs.svg" alt="Top languages" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LonleyOnly1/LonleyOnly1/HEAD/profile/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LonleyOnly1/LonleyOnly1/HEAD/profile/snake.svg" />
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/LonleyOnly1/LonleyOnly1/HEAD/profile/snake.svg" />
</picture>

## `$ objdump -d -M intel ./LonleyOnly1`

```objdump
./LonleyOnly1:     file format elf64-x86-64

Disassembly of section .text:

0000000000401000 <_start>:
  401000:       31 db                   xor    ebx,ebx

0000000000401002 <evolve>:
  401002:       e8 19 00 00 00          call   401020 <think_deeply>
  401007:       e8 24 00 00 00          call   401030 <build_efficiently>
  40100c:       48 ff c3                inc    rbx
  40100f:       eb f1                   jmp    401002 <evolve>
```

> **Code is not just written. It’s engineered.**
>
> Think deeply. Build efficiently. Keep evolving.

<img src="https://komarev.com/ghpvc/?username=LonleyOnly1&label=profile%20views&color=0077ff&style=flat-square" alt="Profile views" />
