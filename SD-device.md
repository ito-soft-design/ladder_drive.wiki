## TOC

[SD0](#sd0) [SD1](#sd1) [SD4-SD7](#sd4) [SD16-SD29](#sd16)

## <a name="sd0"> SD0

Interaction register; programmer to plc.

|bits|15|14|13|12|11|10|9|8|7|6|5|4|3|2|1|0|
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|
| | | | | | | | | | | | | | |clear program request|stop request| |

### stop request

0 : no request  
1 : "stop request" to the plc. If it was accepted, "running cycle" bit in SD1 is turn off(0).  

### clear program request

0 : no request  
1 : "clear program request" to the plc. If it was accepted, "cleared program" bit in SD1 is turn on(0).  

## <a name="sd1"> SD1

Interaction register; plc to programmer.

|bits|15|14|13|12|11|10|9|8|7|6|5|4|3|2|1|0|
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|
| | | | | | | | | | | | | | |cleared program|running cycle| |

### running cycle

If it's on(1), the plc is running.

### cleared program

Turn on it when program was cleared by "clear program request".  
Turn off it when "clear program request" is turn off.  


## <a name="sd4"> SD4-SD7

Result stacks.  
This area is used to record bit status at each point of the program.  

- SD4: Stack level  
- SD5 - SD7: Stack  


## <a name="sd16"> SD16-SD29

Reserved for [irBoard](http://irboard.itosoft.com).  
This area is used to interact with [irBoard](http://irboard.itosoft.com).  

- SD16: Current display page No. (irBoard -> PLC)
- SD17: Communication status. (irBoard -> PLC)
- SD18: Request to display page No. (PLC -> irBoard)
- SD19: Status of PLC. (PLC -> PLC)
- SD20-SD29: Permission (irBoard -> PLC)


