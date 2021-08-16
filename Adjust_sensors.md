### **Adjust the sensors**

To get reliable sensing of the train you need to adjust the sensitivity of each sensor. This is a simple task. Using a small screwdriver turn the preset resistor on the sensor until the "OUT" Led on it turns on, then back of the preset until it goes out. By careful adjustment you should be able to get the sensor to trigger OK at a distance of up to 5cm or so. HOWEVER be aware that ambient light will effect this and can cause false triggering, it's better to go for the minimum required setting for your layout - most likely around 2-3CM.
If all is well you can program the chip with this command (don't forget the HEX file has to be in the same directory and you need to use the correct com port)

pp3.exe -c COM30 -s 1700 -t 18f47q10 hexfile.HEX

It should complete without error. You’re done! Further information can be found on the Github website.