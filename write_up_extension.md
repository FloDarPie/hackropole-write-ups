# Extension

<https://hackropole.fr/fr/challenges/reverse/fcsc2025-reverse-extension/>

## Setup

The challenge claims that this `extension.elf` file is a dump of the flash memory of an
[ESP32 microcontroller](https://en.wikipedia.org/wiki/ESP32). As such, it is compiled for the
Tensilica Xtensa architecture (the [ISA](https://en.wikipedia.org/wiki/Instruction_set_architecture)
used by ESP32 microcontrollers). In order to disassemble it (with Ghidra, `objdump` or any similar
tool), we need to have a recent enough version (with plugins if needed) which supports Xtensa. For
example, Ghidra 12.0.3 has native support for Xtensa.

We can run `file` on the challenge binary:

```console
$ file extension.elf
extension.elf: ELF 32-bit LSB executable, Tensilica Xtensa, version 1 (SYSV), statically linked, not stripped
```

We get two useful pieces of information out of that:

- The binary is statically liked. This is expected, as
  ["bare-metal"](https://en.wikipedia.org/wiki/Bare_machine) binary blobs used in microcontroller
  firmware need to be self-sufficient.
- The binary is not stripped, which will make decompilation much easier.

Since this is a "bare metal" binary, there is no "traditional" OS like Linux underneath. By looking
at the output of `strings` (or at the symbols in Ghidra), we can see that it's running
[FreeRTOS](https://en.wikipedia.org/wiki/Freertos). By looking in the ESP32/FreeRTOS programming
docs, we can see that the entry point is the
[`app_main()`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/startup.html#application-startup)
function, so we can start by looking at that.

## Entry point

In `app_main()`, we immediately see a few `esp_*` functions, which seem to be related to Espressif's
[`console` module](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/console.html).
For instance, we see the following code:

```c
int iVar1;
char *pcStack_50;
undefined *puStack_4c;
code *pcStack_44;
undefined4 *puStack_40;

// ...

memset(&pcStack_50,0,0x1c);
pcStack_50 = s_checkflag_3f4038dc;
puStack_4c = &DAT_3f4038e8;
pcStack_44 = checkflag;
puStack_40 = &checkflag_args;
iVar1 = esp_console_cmd_register(&pcStack_50);
```

Some quick searching reveals that
[`esp_console_cmd_register()`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/console.html#_CPPv424esp_console_cmd_registerPK17esp_console_cmd_t)
(unsurprisingly) is used to register a "command handler", i.e., a function to call when a specific
"command" is invoked. We can use the signature of that function to rename and retype some variables
to make this a bit clearer:

```c
int result;
esp_console_cmd_t checkflag_cmd;

// ...

memset(&checkflag_cmd,0,0x1c);
checkflag_cmd.command = CHECKFLAG_NAME;
checkflag_cmd.help = &CHECKFLAG_HELP;
checkflag_cmd.func = checkflag;
checkflag_cmd.argtable = &checkflag_args;
result = esp_console_cmd_register(&checkflag_cmd);
```

But what is `checkflag_args`? Well, it seems to come from `arg_str0()`, which turns out to be an
[Argtable function](https://www.argtable.org/docs/arg_api_parsing.html#c.arg_str0). It would be
tedious to go ahead and type everything, and this is enough information to know that
`checkflag_args` is a piece of memory storing argument parsing code for the `checkflag` function.

The rest of the `app_main()` function does not need to be fully typed/cleaned up either to paint a
pretty clear picture of what is going on. It continues by registering a "help" command via
[`esp_console_register_help_command()`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/console.html#_CPPv433esp_console_register_help_commandv),
and then finally exposing this "console" it's been setting up to a UART REPL. This is once again
pretty common in embedded firmware. Embedded systems such as microcontrollers often do not have
handy peripherals that traditional computers have, such as a screen or a keyboard, so there is no
"automatic" way to get input to the processor of the microcontroller or to get output out of it
(apart from maybe a couple of LEDs). As such, we need to use some of the microcontroller's
peripherals to connect to something allowing us to get input/output. One of the simplest and easiest
ways is to use the
[UART peripheral](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter), a
common peripheral in many microcontrollers, which allows for serial communication with, say, a
traditional computer. UART is just a serial interface (at the
[data link layer](https://en.wikipedia.org/wiki/Data_link_layer)), and concretely we can use a USB
adapter to connect it to a desktop or laptop computer. As for the REPL, it stands for
["Read-Eval-Print Loop"](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop), which
is a typical loop workflow you have probably already interacted with, for example when using
Python's command-line interactive interpreter: you type in an expression, it gets evaluated, some
output might get printed, and the loop starts over again. In summary, this "UART REPL" is just a
form of "interactive pseudoshell" we can use to communicate with an external user using a keyboard
and screen.

If we zoom back out now, it seems that the firmware is setting up this `checkflag()` command that
the user can execute to check that they have found the flag. We will try to use this to our
advantage by reverse-engineering how `checkflag()` works in order to deduce the flag.

## Checking the flag

Naturally the next step is to look at the `checkflag()` function. I've already retyped and renamed
some things to make it clearer:

```c
int checkflag(int argc,char **argv)

{
  int result;
  
  result = arg_parse(argc,argv,(void **)&checkflag_args);
  if (result == 0) {
    if (*(int *)(checkflag_args + 0x34) == 0) {
      puts(INVALID_ARGUMENTS_MESSAGE);
    }
    else {
      result = verif((char *)**(undefined4 **)(checkflag_args + 0x38));
      if (result == 0) {
        printf(&CORRECT_FLAG_MESSAGE,**(undefined4 **)(checkflag_args + 0x38));
      }
      else {
        puts(&INCORRECT_FLAG_MESSAGE);
      }
    }
  }
  else {
    puts(INVALID_ARGUMENTS_MESSAGE);
  }
  return 0;
}
```

The control flow seems pretty simple. First, the arguments are parsed using
[`arg_parse()`](https://www.argtable.org/docs/arg_api_parsing.html#c.arg_parse), another Argtable
function. If the parsing is successful, a member of the `checkflag_args` structure is checked.
Again, we could go ahead and define this structure using the Argtable docs, but for now we do not
need to know the specifics of which member is being checked; as far as we currently know, this is
standard argument validation after parsing. Next, another function called `verif()` is called (again
with some member of the `checkflag_args` structure), and if its return value is zero then a message
gets printed, stating that we have found the correct flag. The next step is obvious: look at the
`verif()` function.

## Verifying the flag

This function is clearly more complicated than `checkflag()`, and we definitely need to rename some
variables to be able to keep track of things. Upon first inspection, it seems to be (de)obfuscating
some piece of memory in different chunks. Let's start with the first chunk:

```c

/* `char* string` is the only parameter to this function. */
int string_len;
byte edited_string [80];
uint magic_byte;
uint magic_byte_2;
uint i;
uint j;
int offset;

string_len = strlen(string);
if (string_len == 0x18) {
    for (string_len = 0; string_len < 0x18; string_len = string_len + 1) {
      edited_string[string_len] = 0;
    }
    string_len = 0;
    magic_byte = 0x7f;
    while (string_len < 0xc0) {
      for (i = 0; (int)i < 8; i = i + 1) {
        magic_byte_2 = magic_byte & 0x71;
        for (j = 1; (int)j < 8; j = j + 1) {
          magic_byte_2 = (magic_byte_2 ^ (int)(magic_byte & 0x71) >> (j & 0x1f)) & 0xff;
        }
        offset = string_len + 7;
        if (-1 < string_len) {
          offset = string_len;
        }
        edited_string[offset >> 3] =
             edited_string[offset >> 3] ^ (byte)((magic_byte & 1) << 0x20 - (0x20 - (i & 0x1f)));
        magic_byte = magic_byte >> 1 | (magic_byte_2 & 1) << 7;
        string_len = string_len + 1;
      }
    }

    // ... (cut out for now)
}
```

Instead of trying to figure this out with a pen and paper, it's arguably easier to just code it up
ourselves. We could do it in a scripting language like Python, but some of the bit-level operators
can behave differently depending on the type (e.g., in the case of overflows), and we would need to
add quite a bit of code to make such "side effects" work reliably. If we do it in C instead we don't
have to worry about replicating those behaviors, plus we can pretty much just copy and paste this
same code, with some `typedef`s to account for the new types.

This is a minimal implementation that works:

```c
#include <stdio.h>
#include <string.h>

typedef unsigned char byte;
typedef unsigned int uint;

byte verif(char* string) {
    int string_len;
    byte edited_string [80];
    uint magic_byte;
    uint magic_byte_2;
    uint i;
    uint j;
    int offset;

    string_len = strlen(string);
    if (string_len == 0x18) {
        for (string_len = 0; string_len < 0x18; string_len = string_len + 1) {
          edited_string[string_len] = 0;
        }
        string_len = 0;
        magic_byte = 0x7f;
        while (string_len < 0xc0) {
          for (i = 0; (int)i < 8; i = i + 1) {
            magic_byte_2 = magic_byte & 0x71;
            for (j = 1; (int)j < 8; j = j + 1) {
              magic_byte_2 = (magic_byte_2 ^ (int)(magic_byte & 0x71) >> (j & 0x1f)) & 0xff;
            }
            offset = string_len + 7;
            if (-1 < string_len) {
              offset = string_len;
            }
            edited_string[offset >> 3] =
                 edited_string[offset >> 3] ^ (byte)((magic_byte & 1) << 0x20 - (0x20 - (i & 0x1f)));
            magic_byte = magic_byte >> 1 | (magic_byte_2 & 1) << 7;
            string_len = string_len + 1;
          }
        }

        // ... (cut out for now)
    }

    printf("edited_string = \"");
    for (i = 0; i < 80; i++) {
        printf("%c", edited_string[i]);
    }
    printf("\"\n");

    return 0;
}


int main(void) {
    char* input = "abcdefghijklmnopqrstuvwx";

    verif(input);

    return 0;
}
```

Notice that the size of `input` is well chosen such that we enter the outmost `if-then` branch in
`verif()`. This `if-then` basically envelops the entire body of the function, and it returns an
"error" value if the size is not `0x18`.

We can compile and run our `verif.c` program shown above:

```c
$ gcc -g -o verif verif.c
$ ./verif
edited_string = "BQ3ݩi1!>,k+?"
$ ./verif
edited_string = "BQ3ݩi1!>,k+ȈC"
$ ./verif
edited_string = "BQ3ݩi1!>,k+]6"
```

We seem to be getting different outputs with the same input. If we pay some close attention to the
code, this is actually expected: `edited_string` is not initialized and is a stack variable, which
means that it will not be zeroed out (i.e., stored in the
[BSS segment](https://en.wikipedia.org/wiki/.bss)). The operations presented so far zero out the
first `0x18` (24) out of the 80 bytes of `edited_string`, so the rest of them will be random memory
values.

The next instruction is this call to `memcpy()`:

```c
memcpy(edited_string + 0x18,&OBFUSCATED_DATA,0x18);
```

It copies a bunch of hardcoded data onto `edited_string`, partially overwriting it. We can copy that
data over to our `verif.c` program (with `Copy Special... > C Array`, thanks Ghidra!), compile and
run it again:

```c
$ gcc -g -o verif verif.c
$ ./verif
edited_string = "BQ3ݩi1!>,k+9qۓQ:bdBt"
```

Now the output remains consistent across executions with the same input, since we have almost fully
overwritten the `edited_string` buffer with deterministic data.

Next up, we have a breakpoint instruction. I'm sure this is
[completely irrelevant and will not come into play at all](https://en.wikipedia.org/wiki/Foreshadowing).

After the breakpoint, there is another piece of (de)obfuscation, essentially wrapping up the body of
the function:

```c
    /* These are defined above */
    byte result;
    byte hash;

    // ... (cut out for now)

    result = 0;
    for (string_len = 0; string_len < 0x18; string_len = string_len + 1) {
      hash = edited_string[string_len] ^ edited_string[string_len + 0x18];
      edited_string[string_len + 0x18] = hash;
      result = result | hash ^ string[string_len];
    }
    result = result | edited_string[0x18] != 'F' | edited_string[0x19] != 'C' |
                  edited_string[0x1a] != 'S' | edited_string[0x1b] != 'C';
```

Again, let's copy this over to `verif.c`, compile and run:

```c
$ gcc -g -o verif verif.c
$ ./verif
edited_string = "BQ3ݩi1!>,k+FAKE{_BIEN_ESSAYE!_:-)_}"
```

Hm, this is interesting: we get a "fake" flag. Clearly this is not the solution, but we must be
getting close. At this point, we can try something we haven't tried at all yet: changing the input
passed to `verif()`. We can set up a quick and dirty random string generator with a constraint on
the size:

```c
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>


char* random_string(size_t size) {
    char* string = malloc((size + 1) * sizeof(char));
    if (!string) return NULL;

    for (size_t i = 0; i < size; i++) {
        string[i] = 1 + rand() / ((RAND_MAX + 1u) / CHAR_MAX);
    }
    string[size] = '\0';

    return string;
}


int main(void) {
    srand(time(NULL));
    char* string = random_string(0x18);
    if (!string) return 1;

    verif(string);

    free(string);
    return 0;
}
```

The output can vary a little, but the fake flag remains the same:

```c
$ gcc -g -o verif verif.c
$ ./verif
edited_string = "BQ3ݩi1!>,k+FAKE{_BIEN_ESSAYE!_:-)_}Q^d"
$ ./verif
edited_string = "BQ3ݩi1!>,k+FAKE{_BIEN_ESSAYE!_:-)_}@%!5bb"
$ ./verif
edited_string = "BQ3ݩi1!>,k+FAKE{_BIEN_ESSAYE!_:-)_}`!1-qd"
```

If we take a closer look at the entire code of the `verif()` function, it is easy to understand why:
in reality, the `string` parameter (i.e., the input we're feeding the function) does not affect
`edited_string` at all. In reality, it only affects the `result` variable at the very end. If we
look closer, the `hash` variable, which is XORed with each character of `edited_string`, actually
seems to be serving the purpose of a simple equality check with the `string` input. Otherwise put,
at the end, `verif()` just checks that the `string` input is the same as the `edited_string`
deobfuscated flag value, so `verif()` truly just verifies that the flag provided to it is correct.

Now we're stuck. Where else could we look in the binary? There is a ton of symbols since it's
statically linked, and it's not easy to dig through the ESP32
[HAL](https://en.wikipedia.org/wiki/Hardware_abstraction#In_operating_systems) without having to
delve deep into hardware documentation (this is an entire rabbit hole on its own, but essentially
peripherals are memory mapped, meaning that "sending bytes to the UART output" is translated to
"writing bytes at this nondescript memory address").

What about that breakpoint then?

## Breakpoint handler

When we write programs for, say, Linux, we don't have to worry about anything besides providing the
commonly agreed "entry function" (e.g., the `main()` function in C). When working with
microcontrollers, this is different. Often, the CPU will start at a predefined address, and the very
first thing that needs to be done is to set up the
[Interrupt Vector Table](https://en.wikipedia.org/wiki/Interrupt_vector_table), so that the CPU
knows which address to jump to in case of various interrupts. Interrupts can be anything from
"something was received on the UART" to "something crashed or some generic CPU exception happened
and we need to handle restarting". It turns out that there is a special handler to handle breakpoint
instructions. Sure enough, if we look for symbols containing the string `"debug"` in Ghidra, we come
across the `DebugExceptionVector`, which contains the address of a function called
`xt_debugexception()`. The
[Espressif documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/hlinterrupts.html)
seems to indicate that this function is automatically called to handle `BREAK` instructions. Let's
look at that function:

```c
void xt_debugexception(byte *buffer)

{
  *buffer = *buffer;
  buffer[1] = buffer[1] ^ 2;
  buffer[2] = buffer[2] ^ 0x18;
  buffer[3] = buffer[3] ^ 6;
  buffer[4] = buffer[4];
  buffer[5] = buffer[5] ^ 0x66;
  buffer[6] = buffer[6] ^ 0x27;
  buffer[7] = buffer[7] ^ 0x7b;
  buffer[8] = buffer[8] ^ 0x76;
  buffer[9] = buffer[9] ^ 0x2a;
  buffer[10] = buffer[10] ^ 0x69;
  buffer[0xb] = buffer[0xb] ^ 0x26;
  buffer[0xc] = buffer[0xc] ^ 0x35;
  buffer[0xd] = buffer[0xd] ^ 0x35;
  buffer[0xe] = buffer[0xe] ^ 0x75;
  buffer[0xf] = buffer[0xf] ^ 0x69;
  buffer[0x10] = buffer[0x10] ^ 0x70;
  buffer[0x11] = buffer[0x11] ^ 0x45;
  buffer[0x12] = buffer[0x12] ^ 0x3e;
  buffer[0x13] = buffer[0x13] ^ 0xd;
  buffer[0x14] = buffer[0x14] ^ 0x19;
  buffer[0x15] = buffer[0x15] ^ 0x1a;
  buffer[0x16] = buffer[0x16] ^ 0x6b;
  buffer[0x17] = buffer[0x17];
  return;
}
```

Sure enough, this seems to further (de)obfuscate data in a buffer. But what is `buffer` in this
case? Our theory is that it's whatever is on top of the stack when the `BREAK` instruction is
executed. Right before it, there is a call to `memcpy`, and our theory is that the address of
`edited_string` ends up being pushed on the stack. Right after that, when the breakpoint handler is
invoked, it will inherit that address to `edited_string` as an argument.

We can copy this handler over to `verif.c`, and call it instead of the `BREAK` instruction. After
compiling and running, we get this:

```
$ gcc -g -o verif verif.c
$ ./verif
edited_string = "@ᬃ72\Q35q@FCSC{9e23d6cff405da7434}@eg`"
```

Sure enough, `FCSC{9e23d6cff405da7434}` is the flag!

## Full code

This is the full `verif.c` file, used to run the experiments and find the flag:

```c
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>


typedef unsigned char byte;
typedef unsigned int uint;

byte OBFUSCATED_DATA[] = { 0x39, 0x03, 0xb2, 0xef, 0xf8, 0x0e, 0x71, 0xb4, 0xdb, 0x93, 0xf6, 0x51, 0x3a, 0x62, 0xa6, 0xe8, 0x64, 0x9b, 0x81, 0x04, 0x01, 0x42, 0x74, 0xb5, 0x00, 0x00, 0x00, 0x00 };


void xt_debugexception(byte *buffer) {
    *buffer = *buffer;
    buffer[1] = buffer[1] ^ 2;
    buffer[2] = buffer[2] ^ 0x18;
    buffer[3] = buffer[3] ^ 6;
    buffer[4] = buffer[4];
    buffer[5] = buffer[5] ^ 0x66;
    buffer[6] = buffer[6] ^ 0x27;
    buffer[7] = buffer[7] ^ 0x7b;
    buffer[8] = buffer[8] ^ 0x76;
    buffer[9] = buffer[9] ^ 0x2a;
    buffer[10] = buffer[10] ^ 0x69;
    buffer[0xb] = buffer[0xb] ^ 0x26;
    buffer[0xc] = buffer[0xc] ^ 0x35;
    buffer[0xd] = buffer[0xd] ^ 0x35;
    buffer[0xe] = buffer[0xe] ^ 0x75;
    buffer[0xf] = buffer[0xf] ^ 0x69;
    buffer[0x10] = buffer[0x10] ^ 0x70;
    buffer[0x11] = buffer[0x11] ^ 0x45;
    buffer[0x12] = buffer[0x12] ^ 0x3e;
    buffer[0x13] = buffer[0x13] ^ 0xd;
    buffer[0x14] = buffer[0x14] ^ 0x19;
    buffer[0x15] = buffer[0x15] ^ 0x1a;
    buffer[0x16] = buffer[0x16] ^ 0x6b;
    buffer[0x17] = buffer[0x17];
    return;
}


byte verif(char* string) {
    int string_len;
    byte edited_string [80];
    uint magic_byte;
    uint magic_byte_2;
    uint i;
    uint j;
    int offset;
    byte result;
    byte hash;

    string_len = strlen(string);
    if (string_len == 0x18) {
        for (string_len = 0; string_len < 0x18; string_len = string_len + 1) {
          edited_string[string_len] = 0;
        }
        string_len = 0;
        magic_byte = 0x7f;
        while (string_len < 0xc0) {
          for (i = 0; (int)i < 8; i = i + 1) {
            magic_byte_2 = magic_byte & 0x71;
            for (j = 1; (int)j < 8; j = j + 1) {
              magic_byte_2 = (magic_byte_2 ^ (int)(magic_byte & 0x71) >> (j & 0x1f)) & 0xff;
            }
            offset = string_len + 7;
            if (-1 < string_len) {
              offset = string_len;
            }
            edited_string[offset >> 3] =
                 edited_string[offset >> 3] ^ (byte)((magic_byte & 1) << 0x20 - (0x20 - (i & 0x1f)));
            magic_byte = magic_byte >> 1 | (magic_byte_2 & 1) << 7;
            string_len = string_len + 1;
          }
        }
        memcpy(edited_string + 0x18,&OBFUSCATED_DATA,0x18);
        xt_debugexception(edited_string);

        result = 0;
        for (string_len = 0; string_len < 0x18; string_len = string_len + 1) {
          hash = edited_string[string_len] ^ edited_string[string_len + 0x18];
          edited_string[string_len + 0x18] = hash;
          result = result | hash ^ string[string_len];
        }
        result = result | edited_string[0x18] != 'F' | edited_string[0x19] != 'C' |
                      edited_string[0x1a] != 'S' | edited_string[0x1b] != 'C';
    } else {
        result = 1;
    }

    printf("edited_string = \"");
    for (i = 0; i < 80; i++) {
        printf("%c", edited_string[i]);
    }
    printf("\"\n");

    return result;
}


char* random_string(size_t size) {
    char* string = malloc((size + 1) * sizeof(char));
    if (!string) return NULL;

    for (size_t i = 0; i < size; i++) {
        string[i] = 1 + rand() / ((RAND_MAX + 1u) / CHAR_MAX);
    }
    string[size] = '\0';

    return string;
}


int main(void) {
    srand(time(NULL));
    char* string = random_string(0x18);
    if (!string) return 1;

    verif(string);

    free(string);
    return 0;
}
```
