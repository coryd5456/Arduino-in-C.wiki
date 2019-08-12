The Analog to Digital Converter (ADC) is the bridge between the analog world that we interact with, and the digital world that the processor interacts with. ADC's allow us to collect data from a sensor and store it on the chip in either SRAM or the EEPROM. On many of the ATmega series of chips there are multiple analog pins that you can read from in the arduino ide via `analog.write(PIN_NUMBER)`. What you might not know is that on many of the chips such as the ATmega328p, there is just one ADC for the 8 analog pins. Each analog pin is connected via a wire to the one ADC on the chip through an analog multiplexer or MUX for short. By writing to the Multiplexer we can tell the chip which pin to connect to the ADC. In other words it is like each analog pin has a time share with the ADC. The multiplexer is how the manufacturer gets away with only building 1 ADC and having multiple analog pins. 

Now, before you get all mad like you've been lied to about having multiple analog pins. Let's explain why this idea is a good thing. First, it's less hardware that needs to be built, thus leaving space for other important things like SRAM. Secondly, this is a sequential processor that is task based. You can only use 1 pin at a time. Thus by switching which pin has access to the ADC you can effectively hook up 8 devices and analog read each of them 1 at a time. Keep in mind that if you would like to do any sort of comparison between analog values that there is a time delay between samples. 

Now, all that being said the following code shows how to enable an analog pin:

`DDRC &= (1 << DDC5); //sets analog pin 5 as input.`

`ADMUX = (1 << REFS0)|(1 << MUX0)|(1 << MUX2 )|(1 << ADLAR);//sets analog pin 5 as input for ADC`

`ADCSRA = (1 << ADEN)|(1 << ADPS0)|(1 << ADPS1)|(1 << ADPS2);// sets the type to be 8-bits rather than 10-bits`
