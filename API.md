API

* serialportutil.AbstractSerialCommand.setup()	<br>
 Setup/Config serial port here.
* serialportutil.AbstractSerialCommand.processCommand()	<br>
Override this method for you Purpose. 
* serialportutil.AbstractSerialCommand.addConsoleInputSupport()	<br>
Support console input.
* serialportutil.AbstractSerialCommand.addOutputStream(OutputStream)<br>
Add output stream ,can add several times,the serial output will redirect to each outputstream resgisted. when task done each output stream was closed.
* serialportutil.AbstractSerialCommand.setSerialPortConf(SerialPortConf)<br>
Config serial port.
* serialportutil.AbstractSerialCommand.setSerialPortConf(String, int, int, int, int)<br>
Config serial port by portname,speed,databit,stopbit,parityBit.
* serialportutil.AbstractSerialCommand.setSerialPortTimePrefix(boolean)<br>
Set true, each line has a  timestamp. 
* serialportutil.AbstractSerialCommand.setSerialPortCRAsLFCR(boolean)<br>
Set true, each '\n' will be replaced by '\r\n'.
* serialportutil.AbstractSerialCommand.sendCommand(String, int, int)<br>
Send String command ,int delay (ms) ,int repeat times.
* serialportutil.AbstractSerialCommand.sendCommand(String, int)<br>
Send String command ,int delay (ms) 
* serialportutil.AbstractSerialCommand.sendCommand(int, int, int)<br>
Send int command ,int delay (ms) ,int repeat times.
* serialportutil.AbstractSerialCommand.sendCommand(int, int)<br>
Send int command ,int delay (ms)