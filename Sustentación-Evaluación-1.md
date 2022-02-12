# ### Sustentación Evaluación 1

## Alto nivel

* int i
* [RAM=16]=i
* int Screen
* [RAM]=16384 = Screen
* scanner KBD
* [RAM]=24576 = KBD

*  if (KBD=70){
*  i=-1
*  while(i<8192){
*  i=i+1
*  [RAM+1]=Screen
*  Screen=-1 
*  }
*  }
*  if (KBD=67){
*  i=-1
*  while(i<8192){
*  i=i+1
*  [RAM+1]=Screen
*  Screen=0
* }
* }  

***



## Alto nivel aplicado

*    @24576 //KBD
*    D=M   
*    @70    //F Key = i = 70 | if (KBD=70)
*    D=D-A
*    @14    //Black Screen
*    D;JEQ
*    @24576 //KBD
*    D=M
*    @67    //C Key = i = 67 | if (KBD=67)
*    D=D-A
*    @28    //White Screen | 
*    D;JEQ
*    @0
*    0;JMP
*    @16    //i = [RAM=16] 
*    M=-1   //i=-1 | //while(i<8192){
*    @16    //i = [RAM=16] | i=i+1
*    M=M+1  //[RAM+1]=Screen
*    D=M    
*    @16384 //Screen = [RAM]=16384 
*    A=D+A
*    M=-1   //Screen=-1 
*    @8192
*    D=D-A
*    @16    //i = [RAM=16]
*    D;JNE
*    @0
*    0;JMP
*    @16    //i = [RAM=16]
*    M=-1   //i=-1 | //while(i<8192){
*    @16    //i = [RAM=16] | i=i+1
*    M=M+1  //[RAM+1]=Screen
*    D=M
*    @16384 //Screen = [RAM]=16384
*    A=D+A
*    M=0
*    @8192
*    D=D-A
*    @30
*    D;JNE
*    @0
*    0;JMP
