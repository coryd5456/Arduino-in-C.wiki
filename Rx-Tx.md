The rx and tx pins are pretty important as they are how you perform serial communication to get the chip to talk to other chips and your computer. Fun fact, the tx/rx pins at digital pins 0 and 1 on the arduino uno and nano happen to be the same as the ones connected to your PC when you upload the code to it. Thus, you can watch the data being uploaded and transmitted by connecting your scope to pin 1 or pin 0.

The tx and rx register happen to be the same . It also acts as a buffer, you load in an 8 bit number to it, and it will transmit automatically starting from the least significant bit (LSB) to the most significant bit (MSB). Thus, when you watch this on your scope it may look backwards as you will see the smallest bit first and the largest bit last. All of the info on data transfer between chips can be found in chapters 18-20 in the ATmega328p user manual. 



////////////////Notes//////////////////Ch18 is only 4 pages and is pretty short. (This might make for a good SPI tutorial)

In SPI mode we can choose on which part of the Shared Clock (SCK) that the data is determined on. The two bits that handle this are CPOL and CPHA

CPOL = 0 CPHA = 0 Sample (rising edge)

CPOL = 0 CPHA = 1 Setup (rising edge)

CPOL = 1 CPHA = 0 Sample (falling edge)

CPOL = 1 CPHA = 1 Setup (falling edge)
 
The Special function register SPCR contains all of the SPI Control.

////////////NOTES CH19 ////////////////



Code example for writing in C for wiki
``` C
USR0 = 0b11001101;
PORTD = (1<<PORTD5)|(1<<PORTD6);
```

 



![Layout of the RxTx circuit](https://github.com/coryd5456/Arduino-in-C/blob/master/Layout.png)


# Clock Generation
The Clock Generation circuit is where we set the agreed baud rate between the two systems that we are connecting. (How do we see the Clock that we are setting?)

The Baud rate is a term you might be familiar with from playing with uploading to the arduino or the serial monitor. The Baud rate is the agreed upon bit rate between the two devices for transmitting and receiving. On the arduino nano breakout board there is a 16MHz clock which we can use to create a slower clock to communicate to other chips that might be running on a slower clock speed. This is achieved by using a counter. 

9600 bits per second = 9600 bit Hz. Which means that we want to transmit 1 bit at a rate of 9600Hz. Thus, we need to slow the clock down to this speed. 16MHz/ 9600Hz = 1666. which is how high we need to count to achieve this rate. This value is stored in the UBRRn registers to specify the BAUD Rate. 
``` C
#define clkSpeed = 16000000; //16MHz clock speed
#define BAUD = 9600;
unint8_t UBRRn = clkSpeed/BAUD/16 -1; 


``` 
