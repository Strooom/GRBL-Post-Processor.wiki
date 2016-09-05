# No Toolchanges
For the time being, the GRBL-controller and the CNC-machines using it (Openbuilds, Inventables, Shapeoko, X-Carve) don't support automatic toolchange. So it makes no sense to post toolchange-code. On the other hand it makes sense to check that you've not accidentally posted multiple operations in 1 file, needing _different_ tools.

# Return to Home after all operations are completed
When the job is finished, you need the machine to move away from your workpiece so you can easily inspect it, check measures and finally remove it. Although GRBL supports G28, you need to be sure a safe location has been set before.. After some study of G28, I concluded that G53 is actually simpler and more reliable. The Post Processor adds following blocks at the end : 
* retract the spindle  : rapid up to machine Z-3
* shut down spindle (+ short wait for spindle to actually stop)
* rapid back to machine X-10 Y-10

The reason to move to -10, -10, -3 is that going to 0, 0, 0 will possible trigger the limit switches. These safe X,Y,Z-positions can be set in the Parameters-box when posting.

![Setting Safe Location](https://github.com/Strooom/GRBL-Post-Processor/blob/master/images/SettingHomeLocation.PNG)






# How to install a Custom Post Processor in Autodesk Fusion360 ?

simply put the .cps file in the right folder.
On my machine this is

`C:\Users\<your username goes here>\AppData\Local\Autodesk\webdeploy\production\13fa4f7ba18b18f6fd68cb6ab44ba992e0a1b19e\Applications\CAM360\Data\Posts`

