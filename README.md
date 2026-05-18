*This activity has been created as part of the 42 curriculum by <rchavast>.*

# get_next_line

## Description

The goal of this project is to create a function that reads a file descriptor line by line.
Each call to `get_next_line` returns the next line, including the `\n` character when present.
It returns `NULL` when there is nothing left to read or if an error occurred.

This project introduces the concept of **static variables** in C.

---

## Instructions

Compile with:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c
```

You can replace `42` with any positive integer for the buffer size.

---

## Algorithm

The function uses a `static` variable called `stash` to store data between calls.

On each call, it reads from the file descriptor by chunks of `BUFFER_SIZE` bytes and appends them to the stash until a `\n` is found. It then extracts the first line, cleans the stash to keep only the leftover data, and returns the line.

This approach avoids reading the whole file at once and works correctly at any buffer size (1, 42, 9999...).

---

## Resources

- [`read(2)` — Linux man page](https://man7.org/linux/man-pages/man2/read.2.html)
- [Static variables in C — GeeksForGeeks](https://www.geeksforgeeks.org/static-variables-in-c/)
- [42 Norminette](https://github.com/42School/norminette)

**AI usage:** Claude was used to help write and structure this README. The code was written by the student without AI assistance.