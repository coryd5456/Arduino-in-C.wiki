Throughout the documentation you'll find a lot of strange declarations. Such as DDRB,ASIC, PORTB,TCCR0A, TIMSK0, and many more. These are all the predefined names for the registers that you are programming to on the board and the bit names for each entry of the 8 bit register. All of the assignments that have been pre-made can be found in the avr/io.h header file for your specific chip. 

For example:

Each of the digital input/output pins of D7,D6,D5,D4,D3,D2,D1,D0 belong to the PORTB register. Thus, by writing to the PORTB register PORTB = 00100101; pins D0,D2,and D5 will be turned on and the rest will be off. Addressing these bits all at the same time is easy, but can become cumbersome if you just want to address a single portion of the PORTB register. For example to turn on an LED on Pin D5. To cope with this the avr/io.h file has the naming scheme PORTB5 for the bit corresponding to pin D5. Thus, if we want to just turn on Pin D5 we can write:

PORTB = (1 << PORTB5);

Which will write a 1 to the 5th bit of the PORTB register. (Note this won't get you all the way to turning on an LED.)

What we haven't declared yet is what we are doing with that bit. Is it an input or an output. To declare which pins are inputs or outputs. We have the DDRB register. Which is the Directed Drive Register B. Thus to turn on the LED we need to set the pin it's connected to as an output and turn it on. 

`DDRB = (1 << DDD5); //Tells the DDRB register to make bit 5 of Port B an output.`

`PORTB = (1 << PORTB5); //Tells pin D5 to be HIGH or On. `

To turn pin D5 off, you would write the following code instead:

`DDRB = (1 << DDD5); //Tells the DDRB register to make bit 5 of Port B an output.`

`PORTB = (0 << PORTB5); //Tells pin D5 to be LOW or Off.`

All together if you wanted to turn PIN D5 on, then off you would write:

`DDRB = (1 << DDD5); //Tells the DDRB register to make bit 5 of Port B an output.`

`PORTB = (1 << PORTB5); //Tells pin D5 to be HIGH or On. `

`PORTB = (0 << PORTB5); //Tells pin D5 to be LOW or Off.`

Note that you only need to identify that the pin is writable in DDRB one time at the beginning of your code. The only time you will need to write to it again is if you would like to make a change to it.There are a few ways you can write to multiple bits in a register at the same time. 

1: You can write to all 8 bits at once via hex.

   `DDRB = 0xFF; // 0xFF is hex for 1111 1111. meaning that all of the bits are high now. `

   `PORTB = 0xFF; // makes every pin connected to PORTB high.`
 
2: You can write to all 8 bits at once via binary.
   
  ` DDRB = 0b11111111; //  meaning that all of the bits are high now. `

   `PORTB = 0b11111111; // makes every pin connected to PORTB high. `

3: You can write to each bit individually as we did before using an OR statement. 

  `DDRB = (1 << DDD0)|(1 << DDD1)|(1 << DDD2)|(1 << DDD3)|(1 << DDD4)|(1 << DDD5)|(1 << DDD6)|(1 << DDD7);`

  `PORTB = (1 << PORTD0)|(1 << PORTD1)|(1 << PORTD2)|(1 << PORTD3)|(1 << PORTD4)|(1 << PORTD5)|(1 << PORTD6)|(1 << PORTD7);`

In my signal generator example I used a resistor later to convert each pin into a specific voltage. Now if you are like me, it's hard to convert your decimal math to binary. In that case I recommend to you the unsigned 8-bit integer data type uint8_t. Which is an integer in 8 bits. Thus, the code uint8_t b = 200; has the stored result 0b11001000. Thus we can very quickly write base 10 values to our registers.

`uint8_t val = 200;`

`DDRD = 0xFF;`

`PORTD = val;`
