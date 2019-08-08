If you are reading this tutorial I assume that you are familiar with the arduino ide, and have at least uploaded one program with it to your arduino development board. The purpose of this post is to do a one-to-one comparison of the arduino framework to the exact same set up in C. Thus if you have any large or past projects that you would like to transfer over, you can. Once you have read through, I hope that you will have a better understanding of how the code is set up in the arduino framework, and also allowing you to transfer your projects over to other development boards and microprocessors that don't follow the arduino framework. 

In the arduino framework you are required to use two functions:

void setup(){
//set up code here
}

void loop(){
// infinite loop code here
}

This code translates to the following in C:

#include <avr/io.h> //contains all of the pin assignments and register names.

void main(){
 //set up code here

 while(1){
  // infinite loop code here
 }

}

As you can see the set up is very similar. However, instead of two functions (setup and loop) you just have one function "main". Additionally you don't have to have the loop function in main. The code:

#include <avr/io.h> 

void main(){
}

will compile and run on your arduino just fine. You also obtain a bit more control over the infinite loop function. Meaning that it no longer has to be infinite. For example if on boot you would like for an operation to just run 5 times you can just write the following code. 

#include <avr/io.h> 

void main(){
 
 while (int i < 5){
  i++;
  //Your loop code here. 
 }

}

Now, those of you who are clever will point out that you can achieve the same thing in the arduino framework as follows:

void setup(){
  while (int i < 5){
  i++;
  //Your loop code here. 
 }
}
void loop(){
}

However, this is an additional loop in C that will consume more power while your device is idling. The same code in C being:

#include <avr/io.h> 

void main(){
 
 while (int i < 5){
  i++;
  //Your loop code here. 
 }
 while(1){
 //redundant while loop that just consumes power.
 }
}
