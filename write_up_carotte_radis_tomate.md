# Write-up for the "carotte radis tomate" challenge

This [challenge](https://hackropole.fr/fr/challenges/crypto/fcsc2025-crypto-carotte-radis-tomate) is a crypto problem.

### First step - identify the problem

We have a python code who encrypt an input document, and an encrypted document with some varibles defined.


#### 1. carotte-radis-tomate.py
The key is generated from ```os.urandom```.

This key is passed through one modulo five time.

Are the modulos special ? *(Crypto question reflexe)* Are they prime/coprime ?

> Yes.
> This refers to the Chinese Remainders Theorem (CRT).

If this modulos was not **coprime**, we should have setup a system of equations to be solved.

>> *The coprime propriety allow an unique solution of the system*

#### 2. output.txt

Here are written the results expected from the unknown key. 

### Second step - find the key 

Without diving in the theory again, we grab the first online tool for solving the CRT problem :
  - https://www.dcode.fr/chinese-remainder

Injected with the data from the two files, we now have the key :
> 58537804506201655097879135670024677446002384165465965481902712238119765745741


Let write a small script for decoding :
```py
    key = 58537804506201655097879135670024677446002384165465965481902712238119765745741
    
    #convert the key to hexadecimal bytes string
    test = bytes.fromhex(hex(test)[2:])

    #reverse the encryption
    enc = '2da1dbe8c3a739d9c4a0dc29a27377fe8abc1c0feacc9475019c5954bbbf74dcedce7ed3dc3ba34fa14a9181d4d7ec0133ca96012b0a9f4aa93c42c61acbeae7640dd101a6d2db9ad4f3b8ccfe285e0d'
    enc = bytes.fromhex(enc)

    E = AES.new(test, AES.MODE_ECB)
    dec = E.decrypt(enc)

    print(f"dec = {dec.decode()}")
```
Well played, now you know about the CRT and cand give back the missing flag:
```FCSC{2c4c4b3be7d86e1642ce6a8bf1bd75f33b9736e5943f51a49fb9327e248c3b6a}```
