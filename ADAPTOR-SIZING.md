##Adaptor sizing.
 
 The components require the current and voltage supplies are
|sl.no|c0mponents name| quantity| current required(1)|voltage required(1)|
|-----|---------------|---------|--------------------|--------------------|
|.1|mg 90s|2|700mA|4.8-7.2v|
|.2|Arduino mega 2650 |1|100mA|5v-12v|

## CALCULATION.

Total current=current for mg90s+current for arduino
                  =2 x 700mA+100 
                  =1500
                  =1.5A


factor of safety=1.5
therefore, current required=1.5*1.5=2.25A
voltage remains same=7.2v.

therefore,the adaptor used should contain 7.2v and 2.25A.

Adaptor to be used is 12V 2A(Adaptor 1) & 5V 1A(Adaptor 2)

Adaptor 1 - 2 servos 

Adaptor 2 - Arduino, sensors(6), LEDs.
