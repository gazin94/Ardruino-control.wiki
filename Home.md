# Hi guys.
Using this code to create PC control from presentation swith Ardruino uno and other interst thinks

***

Addictional libraries: 
*  [jSSC-2.6.0-Release ](https://code.google.com/p/java-simple-serial-connector/)

Keykode
case "34 30 30 31 39 31 38 33 33 35 0D 0A"://CH+
keyPresser.Press(116,50);//F5
 "35 33 31 36 30 32 37 0D 0A"://CH
//Space
"33 38 31 30 30 31 30 36 35 31 0D 0A"://CH-
keyPresser.Press(17,9,50);//Ctrl+Tab
"31 33 38 36 34 36 38 33 38 33 0D 0A"://Prew:
//Left
"33 36 32 32 33 32 35 30 31 39 0D 0A"://Next:
//Rigth
"35 35 33 35 33 36 39 35 35 0D 0A"://Play/Pause
//Shift+F5
"34 30 33 34 33 31 34 35 35 35 0D 0A"://vol-:
//Down
"32 37 34 37 38 35 34 32 39 39 0D 0A"://vol+
//Up
"33 38 35 35 35 39 36 39 32 37 0D 0A"://EQ
//Esc
"33 32 33 38 31 32 36 39 37 31 0D 0A"://0
keyPresser.Press(17,87,50);//Ctrtl+W
"32 35 33 38 30 39 33 35 36 33 0D 0A"://+100
//Ctrl+Shift+Tab
"34 30 33 39 33 38 32 35 39 35 0D 0A"://+200
//Alt+Tab+Tab
"32 35 33 34 38 35 30 31 31 31 0D 0A"://1
//Ctrl+Shift+F10
"31 30 33 33 35 36 31 30 37 39 0D 0A"://2
//Shift+F9
"31 36 33 35 39 31 30 31 37 31 0D 0A"://3
//Ctrl+Shift+T Last 10 closet links
"32 33 35 31 30 36 34 34 34 33 0D 0A"://4
//F11
"31 32 31 37 33 34 36 37 34 37 0D 0A"://5
;//Shift+Esc TaskManager
                 
                case "71952287"://6

                    break;
                case "851901943"://7

                    break;
                case "465573243"://8

                    break;
                case "1053031451"://9