# Get Next Line

*This project has been created as part of the 42 curriculum by talkhati.*

## Description

Get Next Line is a function that returns a line read from a file descriptor. It reads text one line at a time, making it useful for reading files or standard input efficiently.

Key learning objectives:
- Understanding and using static variables in C
- Working with file descriptors and the `read()` system call
- Managing dynamic memory allocation and buffers

## Instructions

### Compilation

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c
```

### Usage

```c
#include "get_next_line.h"
#include <fcntl.h>

int main(void)
{
    int fd = open("file.txt", O_RDONLY);
    char *line;
    
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

### Function Prototype

```c
char *get_next_line(int fd);
```

**Returns:** The line read (with `\n`) or `NULL` if EOF/error

## Algorithm

### Strategy
Uses a **static buffer** to maintain state between function calls, storing leftover data from previous reads.

### Steps
1. **Read Data**: Use `read()` with `BUFFER_SIZE` to read chunks from fd
2. **Accumulate**: Append read data to static buffer until `\n` is found or EOF
3. **Extract Line**: Find `\n`, extract everything up to and including it
4. **Update Buffer**: Keep remaining data in static buffer for next call
5. **Return**: Allocated string containing the line

### Why This Algorithm?
- **Efficient**: Minimizes `read()` calls, doesn't load entire file into memory
- **Flexible**: Works with any buffer size (1, 42, 10000+)
- **Correct**: Handles partial reads and preserves data across calls using static variables

## Bonus

- Manage multiple file descriptors simultaneously using an array of static buffers
- Use only one static variable for entire implementation

## Project Structure

```
get_next_line/
├── get_next_line.h
├── get_next_line.c
├── get_next_line_utils.c
└── get_next_line_bonus.{c,h} + utils_bonus.c
```

## Resources

### Documentation
- [read(2) man page](https://man7.org/linux/man-pages/man2/read.2.html)
- [Static Variables in C](https://www.geeksforgeeks.org/static-variables-in-c/)

### Testing
- [gnlTester](https://github.com/Tripouille/gnlTester)
- Test with buffer sizes: 1, 42, 9999

### AI Usage
AI was not used in this project per 42 guidelines. Implementation achieved through:
- Reading documentation on file I/O and static variables
- Peer discussions and debugging
- Testing with various buffer sizes and edge cases

## Key Concepts

**Static Variables**: Maintain value between function calls, allowing state persistence without globals

**Edge Cases**: Empty files, no trailing newline, very long lines, multiple `\n`, invalid fd

## Notes

- Works with any `BUFFER_SIZE`
- Each line includes `\n` (except last line if file doesn't end with `\n`)
- Allowed functions: `read`, `malloc`, `free`
- Forbidden: `libft`, `lseek()`, global variables
