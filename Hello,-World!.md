Open up any editor you want and create a new file `main.vac`.
```
  import std.io
  
  var64 main() 
  {
      call writeln('Hello, World!', 13)
      ret 0
  }
```
Go on to terminal and type.
```bash
$ vacuum -o test -i main.vac
$ ./test
$ Hello, World!
```
Congratulations!
