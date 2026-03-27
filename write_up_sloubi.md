# Sloubi

This [challenge](https://hackropole.fr/fr/challenges/reverse/fcsc2025-reverse-sloubi) is a reverse problem.

### First step - gather intelligence

First reflexe, take your favorite decompiler (*here binary ninja*) and observe : 

```asm
004011c9    int32_t main(int32_t argc, char** argv, char** envp)

004011d5        void* fsbase
004011d5        int64_t rax = *(fsbase + 0x28)
004011ff        char buf[0x30]
004011ff        int32_t result
004011ff        
004011ff        if (fgets(&buf, n: 0x28, fp: __TMC_END__) != 0)
00401226            uint64_t var_78_1 = strlen(&buf)
00401226            
00401240            if (var_78_1 != 0 && buf[var_78_1 - 1] == 0xa)
0040124a                buf[var_78_1 - 1] = 0
0040124f                var_78_1 -= 1
0040124f            
00401259            if (var_78_1 == 0x20)
004012bb                char var_38[0x28]
004012bb                
004012bb                for (int64_t i = 0; i u< var_78_1; i += 1)
004012aa                    var_38[modu.dp.q(0:(i * 0x11 + 0x33), var_78_1)] = buf[i]
004012aa                
004012c8                var_38[var_78_1] = 0
004012c8                
004012e3                if (strcmp(&var_38, "4B}mCuCNJmeVhvCzQusFHS7{2gCBCrQW") != 0)
00401300                    puts(str: "Nope.")
004012e3                else
004012ef                    puts(str: "Congrats! You can use this flag to validate the challenge.")
004012ef                
00401305                result = 0
00401259            else
00401265                puts(str: "Nope.")
0040126a                result = 1
004011ff        else
0040120b            puts(str: "Nope.")
00401210            result = 1
00401210        
0040130e        *(fsbase + 0x28)
0040130e        
00401317        if (rax == *(fsbase + 0x28))
0040131f            return result
0040131f        
00401319        __stack_chk_fail()
00401319        noreturn
```

And that's it, we now have all the intel to finish the challenge :
 - the main function retrieves the user input with **fgets**
 - do some verifications with the **if**
 - perform some computation with a **for**
 - check with a **strcmp**
 - then return **Congrats!** or **Nope.**
 
### Second step - extract data

The raw reversed code can be a little frightening, we can apply some renaming :

 - *var_78_1* := *size*
 - *var_38* := *hash*

Now, thanks to our good intuition renaming, we have a clear view : 

```asm
00401259            if (size == 0x20)
004012bb                char hash[0x28]
004012bb                
004012bb                for (int64_t i = 0; i u< size; i += 1)
004012aa                    hash[modu.dp.q(0:(i * 0x11 + 0x33), size)] = buf[i]
004012aa                
004012c8                hash[size] = 0
004012c8                
004012e3                if (strcmp(&hash, "4B}mCuCNJmeVhvCzQusFHS7{2gCBCrQW") != 0)
00401300                    puts(str: "Nope.")
004012e3                else
004012ef                    puts(str: "Congrats! You can use this flag to validate the challenge.")
```

We have the exact informations :
 - Input size: ```0x20```
 - hashing computation: ```hash[(i * 0x11 + 0x33) % 0x20] = input[i]```  (*the instruction **modu.dp.q** refer to the modulo expression, it's a binary ninja specific notation's*)
 - expected hash: ```4B}mCuCNJmeVhvCzQusFHS7{2gCBCrQW```

### Third step - get the flag

With a python script, we go through the hashing routine with expected hash.

```py
string = "4B}mCuCNJmeVhvCzQusFHS7{2gCBCrQW"
hash_string = ["\0"] * 0x20
for i in range(0x20):

    hash_string[i] = string[(i * 0x11 + 0x33) % 0x20]

print("".join(hash_string))
```

Executing this script yields the rotated flag: "rCWQBsmHu7N2mCVCvQz4u}FCSC{JgeBh".
