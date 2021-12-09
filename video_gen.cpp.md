
# includes
`<avr/interrupt.h>` 
`<avr/io.h>`
`video_gen.h` 
`spec/video_properties.h`
`spec/asm_macros.h` 
`spec/hardware_setup.h`

# functions

## render_setup()

`render_setup(uint8_t mode, uint8_t x, uint8_t y, uint8_t *scrnptr)`

When using the library `render_setup` is called by `TVout::begin`, which does various things to ensure that everything is intialized properly. `mode` determines whether we are using PAL or NTSC. `x` and `y` correspond to `hres` and `vres`. `*scrnptr` is a callback and i dont know anything about callbacks and pointers so lmao i have no clue. some stuff happens, bla bla bla, and then we initialize an `unsigned char` `rmethod` as `(_TIME_ACTIVE*_CYCLES_PER_US)/(display.hres*8)`. after this, we have a `switch case` depending on what `rmethod` is.

So, here we have something important going on. this switch and its cases are determining how we render stuff. the default is to either use `render_line6c` or `render_line3c`, but there is options for `5c` and `4c`



```	// inverted fast pwm mode on timer 1
	TCCR1A = _BV(COM1A1) | _BV(COM1A0) | _BV(WGM11);
	TCCR1B = _BV(WGM13) | _BV(WGM12) | _BV(CS10); 
```