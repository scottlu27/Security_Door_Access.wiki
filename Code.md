# State Machine

There are 4 major parts of state machine, which are ST(Start), Tap, dem(Demonstrate), Error and T(time).

## ST
The beginning of the state machine. Show "Welcome" and instruction for user.
      
        case ST:
      {
        lcd.clear();
        lcd.print("Welcome");
        lcd.setCursor(0, 1);
        lcd.print("Tap or use phone");
        state = tap;
        break;
      }

## Tap

This part is the major part of the state machine. The code of Bluetooth and RFID are all in this sector, first HM-10 will continuously reading data that is available, when data is available, which means user uses phone to open the door, HM-10 can receive the data. Then RFID detect is there a tag, when user's tag has been tapped, it can distinguish whether it is correct card or not.
      
        case tap:
      {  
        Serial.flush();
        while (Serial.available()) {
    delay(3);  
    char c = Serial.read();
    readString += c;    
    }
    if (readString.length() >0) {
    Serial.println(readString);
    if (readString == "open")     
    {
     // Serial.println("1");
          state = dem;
    break;
    }
    readString="";
    }
     // Look for new cards
     if ( ! mfrc522.PICC_IsNewCardPresent()) 
    {
     return;
    }
    // Select one of the cards
    if ( ! mfrc522.PICC_ReadCardSerial()) 
    {
    return;
    }
     //Show UID on serial monitor
    Serial.print("UID tag :");
    String content= "";
    byte letter;
    for (byte i = 0; i < mfrc522.uid.size; i++) 
    {
     Serial.print(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " ");
     Serial.print(mfrc522.uid.uidByte[i], HEX);
     content.concat(String(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " "));
     content.concat(String(mfrc522.uid.uidByte[i], HEX));
    }
    Serial.println();
    Serial.print("Message : ");
    content.toUpperCase();
    if (content.substring(1) == "55 51 12 53") //change here the UID of the card/cards that you want to give access
    {
    state = dem;
    break;
    } 
    else  
    {
    state = Error;
    break;
    }
    } 

## dem
In this part, the LCD will display confirm information and user's name. In addition, the servo will turn on.
     
          case dem:
     {
          lcd.clear();
          lcd.setCursor(0,0);
          lcd.print("Authorized access");
          lcd.setCursor(0,1);
          lcd.print(name);
          time1 = millis();
          myservo.write(180);
          state = T;
          break;
     }

## Error
In this part, the LCD will display denied information when the RFID chip reads a card which is not belong to the user's.

      case Error:
     {
      lcd.clear();
      lcd.setCursor(0,0);
      lcd.print("Access Denied");
      
      time1 = millis();
      state = T;
      break;
     }

## T
In this part, the timer will calculate time and sets time as 5 seconds, which means the text display on the LCD will show up for five seconds, except for the text at the ST state.      

        case T:
      {       
        time2 = millis();

        if ((time2 - time1) >= 5000)
        {
          state = ST;
        }
        else
          state = T;
       break;
      }
    
#  Write Name Into RFID Card
Besides the unique ID of RFID tag, it also have user's name stored in it. In this part, the name will be written into the tag. 
     
     {
      byte dataBlock1 [16]={};
      byte trailerBlock   = 7;
      MFRC522::StatusCode status;
      byte buffer[18];
      byte size = sizeof(buffer);
      status = (MFRC522::StatusCode) mfrc522.PCD_Authenticate(MFRC522::PICC_CMD_MF_AUTH_KEY_A, trailerBlock, &key, &
      (mfrc522.uid));
      CharToByte(name,dataBlock1,16);
      Serial.print(F("write name into block ")); Serial.print(blockAddr);
      Serial.println(F(" ..."));
      dump_byte_array(dataBlock1, 16);
      status = (MFRC522::StatusCode) mfrc522.MIFARE_Write(blockAddr, dataBlock1, 16);
      }
      void dump_byte_array(byte *buffer, byte bufferSize) {
      for (byte i = 0; i < bufferSize; i++) {
        Serial.print(buffer[i] < 0x10 ? " 0" : " ");
        Serial.print(buffer[i], HEX);
     }
     }

# Transfer char to byte
Since name is in char format and information stored in RFID tag is in byte, therefore we need to Transfer char to byte.

    {    
    CharToByte(name,dataBlock1,16);
    }
    void CharToByte(char* chars, byte* bytes, unsigned int count){
    for(unsigned int i = 0; i < count; i++)
        bytes[i] = (byte)chars[i];
    }

