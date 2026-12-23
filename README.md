*This project has been created as part of the 42 curriculum by rivandri.*

## ft_printf

### Description

ft_printf is a reimplementation of the standard C function `printf`.

The goal of this project is to reproduce part of the behavior of the original
printf function from the C standard library.

This project focuses on:

- understanding variadic functions using `stdarg.h`
- parsing format strings
- handling multiple data types and base conversions
- managing low-level output using `write`
- replicating the exact return value behavior of `printf`.

Supported conversions:

- %c – Character
- %s – String
- %p – Pointer address (hexadecimal format)
- %d – Decimal integer
- %i – Integer (base 10)
- %u – Unsigned decimal integer
- %x – Hexadecimal (lowercase)
- %X – Hexadecimal (uppercase)
- %% – Percent symbol.

The codes in this project are conformable to Norm 42.

### Instructions

#### To compile the library:

```make```

This will generate : libftprintf.a

#### To clean object files:

```make clean```

#### To remove both object files and the library:

```make fclean```

#### To rebuild everything from scratch:

```make re```

#### To use it in your project:

```cc -Wall -Wextra -Werror main.c libftprintf.a```

Make sure ft_printf.h is included in your source files (main.c).

#### Usage example

```c

#include "ft_printf.h"

int main (void)
{
    int     nb = 42;
    char    *str = "This is just a test";
    char    c = 'A';

    ft_printf("%c\n", c);
    ft_printf("%s\n", str);
    ft_printf("%d\n", nb);
    ft_printf("%x\n", nb);
    ft_printf("%%\n");

    return (0);
}
```

### Resources

- Linux man pages: man printf, man stdarg
- GeeksforGeeks : [Variadic Functions in C](https://www.geeksforgeeks.org/c/variadic-functions-in-c/)
- tutorialspoint : [Variadic Function in C](https://www.tutorialspoint.com/cprogramming/c_variadic_functions.htm)

AI was used to structure the project README and to understand variadic functions.

### Algorithm and Data Structure

#### Parsing Strategy

The format string is processed character by character.

Algorithm:

1. Iterate through the format string.
2. If the current character is not '%', print it directly.
3. If '%' is found:
   - Move to the next character.
   - Identify the conversion specifier.
   - Call the corresponding conversion function.

This parsing approach ensures no unnecessary memory allocation

#### Variadic Arguments Handling

The project uses:

- va_start
- va_arg
- va_end

Each conversion extracts the correct type using `va_arg`.

Example:
- `%d` → `va_arg(args, int)`
- `%p` → `va_arg(args, void *)`

#### Number Conversion

Instead of allocating memory dynamically, numbers are printed recursively.
This avoids:
- Using malloc
- Creating temporary buffers
- Memory leaks

#### Pointer Handling

Pointers are cast to `unsigned long` to ensure proper representation of memory addresses.
If the pointer is NULL, `(nil)` is printed to match the behavior of the original printf.

#### Data Structures

No dynamic data structures were used.

Reasons:
- The project does not require buffering
- Output is written directly to stdout
- This reduces memory usage and complexity

This design ensures simplicity, efficiency, and memory safety.