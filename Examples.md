# Simple Send & Receive

```c
#include <xc.h>
#include "uart.h"
// ...
void main(void)
{
    uart_init();

    TRISD = 0x00; // output
    ANSELD = 0x00; // digital

    putch(0b1010); // send '0b 0000 1010' via uart

    while(1);
}

void interrupt ISR() // won't work in C99
{
    if (RCIF) // uart interrupt
    {
        LATD = RCREG; // display the received byte      
        RCIF = 0;
    }
}
```

## using printf
```c
#include <xc.h>
#include "uart.h"
#include <stdio.h>
// ...
void main(void)
{
    uart_init();

    float val = 3.14;
    printf("#SFC 2, %.2f\n", val);

    while(1);
}
```