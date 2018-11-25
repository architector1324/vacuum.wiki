- Memory model - **flat**.
- Registers.
```
  ; 64 bit: r0, r1, r2, r3, r4, r5, r6, r7
  ; 32 bit: r32_0, ..., r32_15
  ; 16 bit: r16_0, ..., r16_31
  ; 8 bit: r8_0, ..., r8_63
  ; 128 bit: r128_0, ..., r128_7

  ; r0 consists of r32_0, r32_1
  ; r32_0 consists of r16_0, r16_1
  ; r16_0 consists of r8_0, r8_1
```

- Sending data.
```
  ; (snd from, to)
  ; snd r, r
  ; snd number, r
  ; snd number, [address]
  ; snd address, r
  ; snd [address], r
  ; snd r, [address]
  ; snd address, [address]
  ; snd [address], [address]
```

- Math
```
  ; (add to, from, from)
  ; add r, r, r
  ; add r, number, r
  ; add r, r, number
  ; add r, number, address
  ; add r, address, number
  ; add r, number, [address]
  ; add r, [address], number
  ; add r, number, number
  ; add r, [address], [address]  
  ; add [address], r, r
  ; add [address], number, r
  ; add [address], r, number
  ; add [address], number, address
  ; add [address], address, number
  ; add [address], number, [address]
  ; add [address], [address], number
  ; add [address], number, number
  ; add [address], [address], [address]  

  ; (mul to, from, from)
  ; (div to, numerator, denomimator)
  ; (or to, from, from)
  ; (and to, from, from)
  ; (xor to, from, from)
  ; same

  ; (not from, to)
  ; not r, r
  ; not number, r
  ; not number, [address]
  ; not address, r
  ; not [address], r
  ; not r, [address]
  ; not address, [address]
  ; not [address], [address]

  ; (inc from, to)
  ; (dec from, to)
  ; same
```

- Goto.
```
  ; go [address]
  ; go r
  ; go [r]  
```

- Stack.
```
  ; push any
  ; pop any
```