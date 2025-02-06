Once you have completed the hardware and software setup, you can start using the frontend to manage the simulation!

# Connecting Boards to the Dashboard
1. Naviagte to http://localhost:5137 (or the IP address of the computer the dashboard is running on if you would like to control it from a different device).
2. Click on the "Connect Device" link
3. Enter a name for the first device
4. Connect or power on the first board
> Note: Again, it is easiest to connect one board at a time
5. Click the "Add Device" button

6. A window will pop up asking which serial port you would like to connect. The port will most likely be named "PicoArduino". If you only have one board connected, there will only be one option with this name. Select the port of the board and click "Connect".

![ports](https://github.com/user-attachments/assets/59cbcdf1-b48a-45ab-8731-e1fb4dd5f5aa)

7. The board is now added. 
> Note: You can click the "Identify" button for any of the connected ports. This will blink the LED 6 times to indicate which board corresponds to that port.

8. Connect and add the remaining boards one at a time. You do not have to disconnect or power off boards once added. Previously added ports will show up as "Paired". When you go to add the next board, select the port that does not say "Paired". Give each board a unique name.
> Note: The names are for your reference only. You can name the boards whatever you like.

![second](https://github.com/user-attachments/assets/9541d6c9-b3dd-4c6c-9e1f-a544081817e7)

9. Once you have connected all the boards, navigate to the "Home" tab

10. If you have successfully connected all the boards, you should see a serial console for each on the home page

![consoles](https://github.com/user-attachments/assets/f174f828-d3ac-4d35-a8e1-db0573878116)


# Uploading CAN Traffic
You can upload a log in the standard [can-utils](https://github.com/linux-can/can-utils) candump format. This will be the CAN traffic that will be played on the testbed. 
1. Click the "Choose File" button and select the file that contains your CAN traffic.
2. The file name will be shown next to the "Choose File" button when the file is uploaded.

![upload_file](https://github.com/user-attachments/assets/c06cecb6-302d-4776-91bd-f35927d667e3)

# Setting CAN ID Filters
Each CANBed RP2040 board has 6 hardware filters. This means they can be configured to filter up to 6 individual CAN IDs. You can select the IDs that you want each board to receive. If you do not select any IDs for a board, it will receive all messages. If you know what IDs correspond to a certain component, you can have one of the boards represent that component and only process messages with those IDs. For example, if you knew that the id `0x5B0` corresponded to the Instrument Cluster, you could name one of your boards "Cluster" and set the filter to `0x5B0`.
1. Use the dropdown menu under each console to select IDs to filter on that board. The dropdown will show each ID that was found in the CAN dump
2. Once you have selected the IDs for each board that you want to filter, click the "Upload IDs to ECUs" button. This will set up the hardware filters on each board. It will also display all the messages that each board should receive. When the simulation is started, these messages will be checked off as they are received. 

![filters](https://github.com/user-attachments/assets/1e154a55-a5bb-4e09-b405-d3533bd86ed5)

# Run the Simulation
Once you have uploaded the CAN dump to the Sender and uploaded ID filters to the ECUs, you are ready to run the simulation.
1. Click the "Start Simulation" button at the top of the page.
2. As messages are received, a checkmark (✔️) will appear next to them. If a message is not received, it will not have a checkmark. If an unexpected message was received (one that was not in the CAN dump or one that didn't match the ID filters), it will have an exclamation (❗) next to it. This can be useful for testing attacks because it allows you to see if the attack successfully injected a message or prevented a message from being received. Also, next to each received message is a time in milliseconds. This is the amount of time from the beginning of the simulation that the message was reported as received by the board.

![received](https://github.com/user-attachments/assets/f30ec27d-2028-44db-bf68-05550aed33b9)

# Ignoring IDs
If you are connecting a real component to the testbed, it will likely transmit CAN messages of its own. This can cause many "unexpected" messages to be displayed as they will not be in the log file that you are replaying. If a component sends messages with certain IDs, you may want to ignore them by following the steps below.
1. Click on the "Ignore IDs" button. Enter the IDs you would like to ignore in hexadecimal format (eg. 5B0)
2. You may want to save presets of IDs to ignore for different components. Enter a name for the set (eg. Instrument Cluster) and save. This set can now be recalled in the future by clicking on the "Instrument Cluster" button.
3. Click "Upload". These IDs will now be ignored by all the boards.

# Testing an Attack
1. Choose one of the boards to be the "attacker"
2. Click the "Configure Attack" button under that board
3. Select an attack type (Currently only "replay")
4. Set the attack parameters. For a replay attack, they are the message to replay, the number of times to repeat that message, the interval to replay the messages, and the start time. The message is in ID#DATA format, like a message is represented in the candump log. Repeat is the number of times that message will be replayed. The interval is the amount of time in between replays if the repeat is greater than 1. The start time is the amount of time to wait after the first CAN message is received before replaying the message.
5. Click the "Configure" button. You should see some output in that board's console confirming the configuration.

![replay_conf](https://github.com/user-attachments/assets/f422baa7-92d8-4ca0-a3d0-2eccea8840aa)

6. Restart the simulation and look for the injected messages. They should have exclamations since they are unexpected messages.

![replay_msgs](https://github.com/user-attachments/assets/80eefe2f-5428-4788-be7a-f67e52a5b7b6)

# Writing Firmware for Custom Mitigations
The Arduino code can be modified to test different mitigations. Both the `sender.ino` and `CANBed.ino` files have a placeholder function called transformData that can be used to transform data before it is sent (for `sender.ino`) or before it is processed (for `CANBed.ino`).
```c
void transformData(unsigned char *transformedData, unsigned char *data, int dataLength)
{
  // Add code here to transform the data before sending
  for (int i = 0; i < dataLength; i++)
  {
    transformedData[i] = data[i];
  }
}
```
As an example, encryption and decryption using the `ChaCha20` algorithm was implemented in the `sender_encryption.ino` and `CANBed_encryption.ino` files in the `rp2040` directory of this repository. You can flash these files using the methods found in the [Software Setup](https://github.com/trevormcclellan/CAN-Testbed/wiki/Software-Setup) portion of the Wiki to try them out.
For example, here is a snippet from `sender_encryption.ino` showing how the `transformData` function is used to encrypt data before sending it:
```c
void encryptData(unsigned char *encryptedData, unsigned char *data, int dataLength)
{
    chacha.setKey(key, 32);
    chacha.setIV(nonce, 12);
    chacha.encrypt(encryptedData, data, dataLength);
}

void transformData(unsigned char *transformedData, unsigned char *data, int dataLength)
{
    // Add code here to transform the data before sending
    encryptData(transformedData, data, dataLength);
}
```

and from the `CANBed_encryption.ino` file showing how the `transformData` function is used to decrypt data before processing it:
```c
void decryptData(unsigned char *decryptedData, unsigned char *data, int dataLength)
{
    chacha.setKey(key, 32);
    chacha.setIV(nonce, 12);
    chacha.decrypt(decryptedData, data, dataLength);
}

void transformData(unsigned char *transformedData, unsigned char *data, int dataLength)
{
    // Add code here to transform the data before processing
    decryptData(transformedData, data, dataLength);
}
```

