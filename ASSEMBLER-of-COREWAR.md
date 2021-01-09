## **Summary of the Assembler chapter of AVOCADOHOOMAN/42-Corewar**
  
  
### **ASSEMBLER’S understanding of champion (.s) files**  

**_Instructions in .s files:_**   
-whitespaces are ignored  
-“One line - one statement”  
-ALWAYS end with a newline \n  
  
**LABELS:**  
-can only contain chars found in LABEL_CHARS  
-must be followed by ‘:’ 
-indicates the statement that follows immediately after  
-labels make it easier to jump in memory, indicating the spot where we want to jump to 
  
**TYPES**  
-**T_REG** can store any data, size 4 bytes  
-number of these limited by REG_NUMBER (16) (r1, r2...r16)   
-All registries except r1 will be initialized to 0. r1 will contain the champion’s number preceded with a ‘-’ sign.  
  
-**T_DIR** (direct argument) consists of the DIRECT_CHAR (%) + a number or a label (in this case preceded with ‘:’)  
-**T_IND** either a number, then just the number itself, or a label, in which case :label (ld 5, r7)(ld :loop, r7)  
  
  
**_Statements in champion files (.s):_**  
-Comments start with ‘#’ or ‘;’  
-NAME_CMD_STRING **.name** -statement: no more than PROG_NAME_LENGTH (128 char), can also be empty “”  
-COMMENT_CMD_STRING **.comment** -statement, COMMENT_LENGTH (2048 char)  
-Any other statements starting with ‘.’ should be considered errors  
-can take 1 to 3 arguments, which are separated by a comma ‘,’  
-specific set of 16 statements (for ex. live, add, zjmp)  
-can be affected by cycles, meaning that they won’t be performed until a certain amount of cycles has been cycled through  
 
_List of the different statements:_
  
**live** (1) (cycles 10)  
-checks that the carriage, which performs the live statement, is alive  
->if the argument value matches the champion’s player number (preceded by ‘-’), the player is alive  
  
**ld** (2)(cycles 5)  
-loads a value into the registry. If T_DIR the value will be the number as is, if T_IND the number will represent an address  
-the registry s the second argument  
-if number 0 written into the registry, set carry flag to 1, otherwise set flag to 0  
-we can only read as many bytes as the registry can hold (we know that to be 4 bytes)  
  
**st** (3) (cycles 5)  
-writes a value from the registry passed as the first argument to either to a second registry, or to a relative address that must be counted  
  
**add** (4) (cycles 10)  
-takes 3 arguments: first and second registry will be added up and placed into whatever the 3rd is  
-if sum 0, set carry to 1, otherwise to 0  
  
**sub** (5) (cycles 10)  
-subtract 2nd arg from 1st, place into 3rd  
-if result 0, set carry to 1, otherwise to 0  
  
**and** (6) (cycles 6)  
-conduct bitwise ‘and’ operation of first two arguments, place result into 3rd  
-same rules concerning ‘carry’  
-if argos T_REG, take values from registries, if T_DIR, take values ‘as is’, if T_IND  
read 4 bytes from ‘current position + <ARGUMENT> % IDX_MOD’  
  
**or** (7) (cycles 6)  
-same as ‘and’ , but bitwise operation is ‘or’  
  
**xor** (8) (cycles 6)  
-same as ‘and’ , but bitwise operation is ‘exclusive or’  
  
**zjmp** (9) (cycles 20)  
-only happens if carry flag is set to 1  
-jumps to another address by  updating the value of PC to the address: current position + <FIRST_ARGUMENT> % IDX_MOD.   
  

**ldi** (10) (cycles 25)  
-3 arguments, last one is a registry where the value will be written and this value will be 4 bytes  
-the value will be determined like this: current position + (<FIRST_ARGUMENT_VALUE> + <SECOND_ARGUMENT_VALUE>) % IDX_MOD  
-if arg1 and/or arg2 are T_REG, the sum is the sum of the contents of the two registries  
-if T_DIR, the values are ‘as is’  
-only arg1 can be T_IND, read 4 bytes at the address - current position + <FIRST_ARGUMENT> % IDX_MOD.  
  
**sti** (11) (cycles 25)  
-writes the value found in the registry of arg1 into the address - current position + (<SECOND_ARGUMENT_VALUE> + <THIRD_ARGUMENT_VALUE>) % IDX_MOD  
  
**fork** (12) (cycles 800)  
-makes a copy of the carriage and passes it into the address <FIRST_ARGUMENT>% IDX_MOD.  
 
**lld** (13) (cycles 10)  
-loads the value of arg1 into the registry (arg2)  
-if arg1 is T_IND we will read 4 bytes of the value at the address - current position +<FIRST_ARGMENT>. Without truncating by modulo.  
  
**lldi** (14) (cycles 50)  
-very similar to ldi: reads 4 byt****es, which it writes into the registry passed as arg3  
-value passed into the address, which is formed according to the following principle: current position + (<FIRST_ARGUMENT_VALUE> + <SECOND_ARGUMENT_VALUE>).  
-no truncation by modulo, however there the basic ‘truncate by modulo’ still remains to get the value from T_IND type argument  
  
**lfork** (15)(cycles 1000)  
-similar to fork  
-a new carriage is created at the address: current position + <FIRST_ARGUMENT>. In the lfork statement, truncation by modulo is not necessary.  
  
**aff** (16)(cycles 2)  
-1 argument  
-takes the value from registry and converts it to char and displays it as ASCII  


