# Mille fautes

This [challenge](https://hackropole.fr/fr/challenges/hardware/fcsc2025-hardware-mille-fautes/) is a fault attack problem.

### First step - identify the attack

This challenge come with a lot of ressources, to allow us to reproduce the attack.

But, only the log ```mille-fautes.txt`` need our interest.

The function attacked is a *square & multiply* exponentiation routine.

It is used to compute modular exponentiation efficiently by exploiting the binary properties of the number.

It operate as :
```py
input = 110101  # 53
power = '1000100' # 68

result = 1

# binary number read left to right
for bit in power:
    result = result * result    # square
    if bit == '1':
        result = result * input # multiply
```

Each bit causes:
 - one square
 - optionally one multiply


With this example, if we fault the ```multiply``` branch and observe the result, we can determine if the bit targeted was a :
 - ```0``` : nothing change
 - ```1``` : an impact on the result

And repeting this process for all the bits of the secret exponent allow us to 
identify each bit.

### Second step - read the log

The log start with : 

```
N = 138382...
Enter the index of the instruction you want to fault
>>>     0     3 11268 False
```

*The **N** value is offered to repeat the experience.*

What we have under is :

> For the first bit of the secret exponent, with a fault at instruction **$3**, the final result is **False**


We the assembly, we note were the attack is achieved : 
```
    MOV     R0, #0                                                  $0
    MOV     R1, #1                                                  $1
    MOV     R2, R1          ;initialize output with 1               $2
loop:
    MUL     R4, R2, R6      ;current_result * A     (multiply)      $3 -$14
    MOD     R4, R4                                                  $4 -$15
    AND     R3, R5, R1      ;read lsb of exponent                   $5 -.
    MUL     R4, R3, R4      ;R4 = current_result * A if lsb is 1    .   .
    XOR     R3, R3, R1                                              .   .
    MUL     R2, R3, R2      ;R2 = current_result if lsb is 0        .
    ADD     R2, R2, R4                                              .
    POW     R6, R6          ;A**2                   (square)        .
    SRL     R5, R5, R1      ;drop lsb of exponent                   .
    CMP     R5, R0          ;is exponent > 0 ?                      .
    JNZR    loop                                                    $13
    STP
```

PERFECT ! The log target the multiply branch !

Let's look the following logs : 
```
>>>     0     3 11268 False
>>>     1    14 11268 True
>>>     2    25 11268 True
>>>     3    36 11268 True
>>>     4    47 11268 False
...
```

We observe, that after the first line, it's always instruction *+11* who's targeted. That's our ```MUL     R4, R2, R6```, our **multiply** branch, who's impacted through the loop.


> Conclusion : read the ```True``` and ```False``` give you the binary representation of the flag.


### Third step - generate the flag

A pretty straight python code is efficient :

```py
key = ''
with open('mille-fautes.txt', 'r', encoding='utf-8') as file:
    for line in file.readlines():
        # ignore noise
        if line[0] != '>':
            continue
        valid = line.split()[4]
        if (valid == "True"):
            key += '0'
        else:
            key += '1'
        pass
    pass
```

Well done, you have now the flag in binary representation !


> The log give you the number in binary representation from index 0 to 1023, so with this script the number is written at inverse, add :
> ```print(int(key[::-1],2))```, to get the correct representation