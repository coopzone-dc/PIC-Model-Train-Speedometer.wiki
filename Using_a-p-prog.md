### **Using a-p-prog**

Step 1
Download the software from https://github.com/jaromir-sukuba/a-p-prog. On the project page click the Green "Code" icon, choose to download as a zip file. Save the file on your computer.

Step 2
Unzip the downloaded file to an easy to find directory (I normally suggest something like c:\prog, this makes it easy to use the command prompt later). It's probably a good idea to put the HEX file in the same directory as the a-p-prog

Step 3

Assuming you have already got a working Arduino setup on your computer, you can now compile the sketch found in the "fw/pp" directory called pp.ino. Upload this to your Arduino board ready for use.

Step 4

Find out what serial port your Arduino connects to on your computer, it's shown in the Arduino-IDE or from Hardware settings. In the example shown on the authors Github site it's COM30

Step 5

You should read through the Github site and get familiar with the process used.

Changing the 18f47q10 settings file

Correct the definition in the file called pp3_devices.dat (found in the sw directory) using something like notepad.exe or your favourite text editor. Look for a line:

**18f47q10  131072  128 7100 FFFF CF_P18F_Q**

Change the 4th field from 7100 to 70E0

This corrects an error in the original file for the device ID of the 18F47Q10 pic chip. Save the new file.

