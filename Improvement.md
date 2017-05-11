# What about locking the door?

So currently my project is just use RFID and Bluetooth to open the door, if sometimes user forget to lock their door, they can use bluetooth to lock the door. And this is very simple to achieve. Just add another state in the state machine and when user press the button "Close", the servo motor will shift 180 degree back. Or use RFID tag to shift servo 180 degree back.

# Receive message when the door is open

If someone else is opening your door, for example your parents, you will receive a message in your phone telling you who is open the door. For instance your father has another RFID card that is authorized by the security system, when he uses his card to open the door, the bluetooth will send a message to all family member that "father" is opening the door. However, right now I just know how to send data from phone to bluetooth, so what I need to develop further is send data from bluetooth to phone. 