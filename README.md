*This project has been created as part of the 42 curriculum by bkaras-g.*

# Libft

## Description

Libft is my own C library, and my first project at 42. It rewrites useful functions of the standard C library and adds new ones. I then reused it in my other C projects.

It contains 43 functions:

| Group | Functions |
|---|---|
| Characters | `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower` |
| Strings | `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_strmapi`, `ft_striteri` |
| Memory | `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc` |
| Conversions | `ft_atoi`, `ft_itoa` |
| Output | `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd` |
| Linked lists (bonus) | `ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`, `ft_lstsize`, `ft_lstlast`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap` |

The folder `Commented functions` explains some of them line by line, and the `*_explained` files explain the Makefile.

## Instructions

You need a C compiler and `make`.

```bash
git clone https://github.com/Komorebi-32/libft.git
cd libft
make bonus
```

`make` builds `libft.a` with the mandatory functions, and `make bonus` adds the linked lists. `make clean`, `make fclean` and `make re` clean up and rebuild.

To use the library, include `libft.h` and link `libft.a`:

```c
#include "libft.h"

int	main(void)
{
	char	**words = ft_split("hello 42 world", ' ');

	ft_putendl_fd(words[1], 1);
	return (0);
}
```

```console
$ cc main.c -I. libft.a -o demo && ./demo
42
```

## Resources

- [Linux manual pages](https://man7.org/linux/man-pages/)
- [GNU Make manual](https://www.gnu.org/software/make/manual/make.html)
- [Subject](fr.subject.pdf) (PDF, in French)

### How AI was used

- AI was used as a teaching assistant. Apart from some rare boilerplate, the code was not generated with AI.
- This README was drafted with Claude (Anthropic) from the source code and the subject.

## License

My code is under the [GPL-3.0](LICENSE) license. The tester in `libftTester` was written by another student.
