# Keypad Overview

The keypad works as a T9 [Text on 9 Buttons] mobile phone keypad. 

If you press a button multiple times [while you're on the encoding mode] then characters assigned to the button will cycle each time you press a button within a short period of time. If you wait about `500ms`, then pressing the button will not cycle the appeared character, instead it will print out a new one after the previous one.

### Changing Alphabet mode to numeric mode

Press `#` to toggle between alpha and numeric mode.

Here is the keypad character map

## Alphabet Keymap
![kpd](http://i.imgur.com/NLxWyjM.png)

## Numeric Keymap
![kpdnum](http://i.imgur.com/z4U7VRP.png)



# Changing Encoding to Decoding mode and vice versa

Press this button to change from encoding to decoding and vice versa

![kpdmode]()


# Encode

If you power up the Arduino Board then the LCD will show `Encode:`

And you're ready to input text with the help of the keypad. 



After writing the text, **Press** and **Hold** any button for performing the encoding operation. After holding about 500ms this message will be shown and the buzzer will buzz according to encoded Morse code.

![encodedmsg]()

# Decode 

Decoding is pretty much the same, the available buttons are 
* DOT (.)
* DASH (-)
* FORWARD SLASH (/)
* SPACE ( )
* BACKSPACE

After giving the input all you need to do is again **Press** and **Hold** any button for performing decoding operation.


