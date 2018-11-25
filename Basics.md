This documentation using the **x86_64** platform as example. For other platforms everything is same exclude registers and some instructions, specified to current platform.

- Declaration variables.
```
  var8 b(5)     ; nasm equalent is b db 5
  var16 w(5)    ; w dw 5
  var32 d(5)    ; d dd 5
  var64 q(5)    ; q dq 5
  var128 t(5)   ; t dq 0, 5
```

- Changing variable value.
```
  var64 a(5)   ; a dq 5
  snd 7, a     ; mov qword[a], 7
```

- Declaration static array.
```
  var64[4] arr(1, 2, 3, 4)   ; arr dq 1, 2, 3, 4
  var64[] arr1(1, 2, 3, 4)   ; arr1 dq 1, 2, 3, 4
  var8[] str('Hello!', 10)   ; str db 'Hello!', 10
```

- Changing static-array values.
```
  var64[] arr(1, 2, 3)   
  snd 4, [arr]               
  snd 1, [arr + 8]

  snd 4, arr[0]   ; better way
  snd 1, arr[1]
```

- Declaration pointers.
```
  var8 a(5)         ; a db 5
  var8 b(7)         ; b db 7
  var64 c(8)        ; c dq 8

  var8 ptr p(a)     ; p dq a
  snd b, p          ; mov qword[p], b (ok)
  snd c, p          ; error, ptr have different type than pointed variable
```

- Changing variable value by pointer.
```
  var64 a(5)
  var64 ptr p(a)

  snd 7, [p]       ; equalent snd 7, a
```

- Declaration changeable type pointers.
```
  var8 a(5)         ; a db 5
  var8 b(7)         ; b db 7
  var64 c(8)        ; c dq 8

  vacuum ptr p(a)   ; p dq a
  snd b, p          ; ok
  snd c, p          ; ok
```

- Declaration struct.
```
  (var8, var64) some('a', 5)                  ; some db 'a', 0, 0, 5, 0
  (var64, (var8, var64)) some0(7, ('a', 5))   ; some0 db 0, 0, 7, 0, 'a', 0, 0, 5, 0
```

- Changing struct value.
```
  (var8 , var64) some('a', 5)
  snd [some], 'b'
  snd [some + 1], 7

  snd 'b', some[0]   ; better way
  snd 7, some[1]

```

- Declaration union.
```
  (var8, var64) pac my_union('a')

  snd 'b', my_union[0]
  snd 8, my_union[1]
```

- Declaration enumeration.
```
  var8 enum nums(ONE, TWO, THREE)
  var64 enum dogs(KENNY, PENNY)

  snd nums.ONE, r0     ; mov rax, 0
  snd nums.TWO, r0     ; mov rax, 1

  snd dogs.KENNY, r0   ; mov rax, 3
```

- Changing the values of several variables or registers.
```
  var8 a(5)
  var64 b(7)

  snd  (6, 8, 9), (a, b, r0)   ; equalent mov byte[a], 6
                               ;          mov qword[b], 8
                               ;          mov rax, 9
```

- Using expressions in declarations and changing variables.
```
  var64 a(5 + 4)   ; a dq 9
  var64 b(a * 3)   ; b dq 0
                   ; mov rax, [a]
                   ; mul 3
                   ; mov [b], rax
```
```
  var64 a(5)       ; a dq 5
  snd a + 4, r0    ; mov rax, [a]
                   ; add rax, 4
  snd r0++, a      ; inc rax
                   ; mov [a], rax
```

- Declaration unchangeable variable.
```
  final var64 a(5)   
  snd 7, a           ; error
```

- Declaration reference (non-changeable pointer).
```
  var64 a(5)
  var64 b(6)
  var64 final ptr p(a)

  snd b, p               ; error
```

- Declaration register-binded variables.
```
  (r0)var64 a(5)   ; mov rax, 5

  snd 8, a         ; ok
  snd 8, r0        ; error while variable a is in scope (see Methods chapter)
```

- Registers template.
```
  (r)var64 a(5)   ; mov rbx, 5
  (r)var8 b(7)    ; mov cl, 7
  snd 8, r0       ; ok
```

- Declaration register-soft-binded variable (reference).
```
  var64(r0) a(5)   ; mov rax, 5
  snd 7, r0        ; ok
  snd 7, a         ; same
```

- Declaration pointer to register.
```
  var64 ptr(r) p(r0)   ; abstract instruction
  snd 5, [p]           ; mov rax, 5
  snd r1, p            ; ok (abstract instruction)
```

- Declaration registers-binded array (for x86_64 platform: var64 max 6 elements, var32 - 12, var16 - 24, var8 - 48).
```
  (r)var64[6] arr(1, 2, 3, 4, 5, 6)   ; mov rax, 1
                                      ; mov rbx, 2
                                      ; mov rcx, 3
                                      ; mov rdx, 4
                                      ; mov rsi, 5
                                      ; mov rdi, 6
```

- Declaration register-binded values in struct.
```
  (var8, (r)var64) some('a', 5)   ; some db 'a'
                                  ; mov rax, 5
```

- Declaration variables in stack.
```
  (s)var8 a(5)                        ; push 5
  (s)var64[] arr(1, 2, 3)             ; push 1
                                      ; push 2
                                      ; push 3

  (s)var8[] str('HelloWorld123456')   ; push 'HelloWor'
                                      ; push 'ld123456'
```