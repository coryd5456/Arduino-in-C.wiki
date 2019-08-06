Throughout the documentation you'll find a lot of strange declarations. Such as DDRB,ASIC, PORTB,TCCR0A, TIMSK0, and many more. These are all the predefined names for the registers that you are programming to on the board and the bit names for each entry of the 8 bit register. All of the assignments that have been pre-made can be found in the avr/io.h header file for your specific chip. 

For example:

Each of the digital input/output pins of D7,D6,D5,D4,D3,D2,D1,D0 belong to the PORTB register. Thus, by writing to the PORTB register PORTB = 00100101; pins D0,D2,and D5 will be turned on and the rest will be off. Addressing these bits all at the same time is easy, but can become cumbersome if you just want to address a single portion of the PORTB register. For example to turn on an LED on Pin D5. To cope with this the avr/io.h file has the naming scheme PORTB5 for the bit corresponding to pin D5. Thus, if we want to just turn on Pin D5 we can write:

PORTB = (1 << PORTB5);

Which will write a 1 to the 5th bit of the PORTB register. (Note this won't get you all the way to turning on an LED.)

What we haven't declared yet is what we are doing with that bit. Is it an input or an output. To declare which pins are inputs or outputs. We have the DDRB register. Which is the Directed Drive Register B. Thus to turn on the LED we need to set the pin it's connected to as an output and turn it on. 

`DDRB = (1 << DDD5); //Tells the DDRB register to make bit 5 of Port B an output.

PORTB = (1 << PORTB5); //Tells pin D5 to be HIGH or On. `

To turn pin D5 off, you would write the following code instead:

`DDRB = (1 << DDD5); //Tells the DDRB register to make bit 5 of Port B an output.

PORTB = (0 << PORTB5); //Tells pin D5 to be LOW or Off.`

