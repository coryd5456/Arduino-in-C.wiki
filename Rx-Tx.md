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
#define UBRRn = clkSpeed/BAUD/16 -1 
``` 
The transfer rate can be doubled by setting the U2X0 bit to high. However, this is mostly for needing to boost to a faster speed than one would otherwise use in normal operation. 

You can also set the clock externally if you are using it as a slave to another device. (synchronization register?) The XCKn pin is used as the external input/output clock. 

Setting the Format you wish to transmit and recieve data in can be done with the UCSZ register. 

Parity bit is set automatically. 


Transmit Flag
TXC0 = transmit complete
This flag is useful in half duplex set ups and is automatically cleared when a transmit is complete. 

UDRE0 = data register is empty.
This flag indicates that the transmit buffer is ready to receive new data. 

UDR0 = the data register to be filled. 

///////receiving///////
RXEN0 = enable bit for receiving 

clock recovery logic can be used to sync the timing of the transmitter from the other chip to the ATmega328p.

19.10.2 UCSRnA – USART Control and Status Register n A
Bit
7 6 5 4 3 2 1 0
RXCn TXCn UDREn FEn DORn UPEn U2Xn MPCMn
Read/Write R R/W R R R R R/W R/W
Initial Value 0 0 1 0 0 0 0 0
UCSRnA
• Bit 7 – RXCn: USART Receive Complete
This flag bit is set when there are unread data in the receive buffer and cleared when the receive buffer is empty (i.e., does
not contain any unread data). If the receiver is disabled, the receive buffer will be flushed and consequently the RXCn bit will
become zero. The RXCn flag can be used to generate a receive complete interrupt (see description of the RXCIEn bit).
• Bit 6 – TXCn: USART Transmit Complete
This flag bit is set when the entire frame in the transmit shift register has been shifted out and there are no new data currently
present in the transmit buffer (UDRn). The TXCn flag bit is automatically cleared when a transmit complete interrupt is
executed, or it can be cleared by writing a one to its bit location. The TXCn flag can generate a transmit complete interrupt
(see description of the TXCIEn bit).
• Bit 5 – UDREn: USART Data Register Empty
The UDREn flag indicates if the transmit buffer (UDRn) is ready to receive new data. If UDREn is one, the buffer is empty,
and therefore ready to be written. The UDREn flag can generate a data register empty interrupt (see description of the
UDRIEn bit). UDREn is set after a reset to indicate that the transmitter is ready.
• Bit 4 – FEn: Frame Error
This bit is set if the next character in the receive buffer had a frame error when received. I.e., when the first stop bit of the
next character in the receive buffer is zero. This bit is valid until the receive buffer (UDRn) is read. The FEn bit is zero when
the stop bit of received data is one. Always set this bit to zero when writing to UCSRnA.
• Bit 3 – DORn: Data OverRun
This bit is set if a data overrun condition is detected. A data overrun occurs when the receive buffer is full (two characters), it
is a new character waiting in the receive shift register, and a new start bit is detected. This bit is valid until the receive buffer
(UDRn) is read. Always set this bit to zero when writing to UCSRnA.

• Bit 2 – UPEn: USART Parity Error
This bit is set if the next character in the receive buffer had a parity error when received and the parity checking was enabled
at that point (UPMn1 = 1). This bit is valid until the receive buffer (UDRn) is read. Always set this bit to zero when writing to
UCSRnA.
• Bit 1 – U2Xn: Double the USART Transmission Speed
This bit only has effect for the asynchronous operation. Write this bit to zero when using synchronous operation.
Writing this bit to one will reduce the divisor of the baud rate divider from 16 to 8 effectively doubling the transfer rate for
asynchronous communication.
• Bit 0 – MPCMn: Multi-processor Communication Mode
This bit enables the multi-processor communication mode. When the MPCMn bit is written to one, all the incoming frames
received by the USART receiver that do not contain address information will be ignored. The transmitter is unaffected by the
MPCMn setting. For more detailed information see Section 19.9 “Multi-processor Communication Mode” on page 158.


19.10.3 UCSRnB – USART Control and Status Register n B
Bit
7 6 5 4 3 2 1 0
RXCIEn TXCIEn UDRIEn RXENn TXENn UCSZn2 RXB8n TXB8n
Read/Write R/W R/W R/W R/W R/W R/W R R/W
Initial Value 0 0 0 0 0 0 0 0
UCSRnB
• Bit 7 – RXCIEn: RX Complete Interrupt Enable n
Writing this bit to one enables interrupt on the RXCn flag. A USART receive complete interrupt will be generated only if the
RXCIEn bit is written to one, the global interrupt flag in SREG is written to one and the RXCn bit in UCSRnA is set.
• Bit 6 – TXCIEn: TX Complete Interrupt Enable n
Writing this bit to one enables interrupt on the TXCn flag. A USART transmit complete interrupt will be generated only if the
TXCIEn bit is written to one, the global interrupt flag in SREG is written to one and the TXCn bit in UCSRnA is set.
• Bit 5 – UDRIEn: USART Data Register Empty Interrupt Enable n
Writing this bit to one enables interrupt on the UDREn flag. A data register empty interrupt will be generated only if the
UDRIEn bit is written to one, the global interrupt flag in SREG is written to one and the UDREn bit in UCSRnA is set.
• Bit 4 – RXENn: Receiver Enable n
Writing this bit to one enables the USART receiver. The receiver will override normal port operation for the RxDn pin when
enabled. Disabling the receiver will flush the receive buffer invalidating the FEn, DORn, and UPEn flags.
• Bit 3 – TXENn: Transmitter Enable n
Writing this bit to one enables the USART transmitter. The transmitter will override normal port operation for the TxDn pin
when enabled. The disabling of the transmitter (writing TXENn to zero) will not become effective until ongoing and pending
transmissions are completed, i.e., when the transmit shift register and transmit buffer register do not contain data to be
transmitted. When disabled, the transmitter will no longer override the TxDn port.
• Bit 2 – UCSZn2: Character Size n
The UCSZn2 bits combined with the UCSZn1:0 bit in UCSRnC sets the number of data bits (character size) in a frame the
receiver and transmitter use.
• Bit 1 – RXB8n: Receive Data Bit 8 n
RXB8n is the ninth data bit of the received character when operating with serial frames with nine data bits. Must be read
before reading the low bits from UDRn.
• Bit 0 – TXB8n: Transmit Data Bit 8 n
TXB8n is the ninth data bit in the character to be transmitted when operating with serial frames with nine data bits. Must be
written before writing the low bits to UDRn.

UCSRnC – USART Control and Status Register n C
