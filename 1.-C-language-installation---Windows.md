based on [mikedane.com/programming-languages/c/](https://www.mikedane.com/programming-languages/c/)

# C language installation - Windows

Download ["Code Blocks" - windows 64 bit (including compiler)](http://www.codeblocks.org/downloads/binaries/)

### "Code Blocks" installation/setup

Select:
New project > Console application > everything else should be self explanatory.
After setup click on the left side > Sources > open main.c

> installation/setup
* Select:
New project > Console application > everything else should be self explanatory.
* After setup click on the left side > Sources > open main.c



> Paste the code:

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    printf("Hello world!\n");
    printf("Hello\n");
    printf("World");
    printf("!\n");

    return 0;
}
```



-----------------------
> Click "Build and run".

Output:

```C
Hello world!
Hello
World!
```