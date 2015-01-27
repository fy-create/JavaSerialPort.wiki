API
<div><br>
</div>
You should extends <font color="#ff0000"><b>AbstractSerialCommand </b></font>for serial port function.
<div><br>
</div>
<div>Normally you only need to override method <font color="#ff0000">setup &amp;&nbsp;<span style="font-size:10pt;background-color:transparent">processCommand.</span></font></div>
<div><br>
</div>
<div><br>
</div>
<div>
<table border="1" bordercolor="#888" cellspacing="0" style="border-collapse:collapse;border-color:rgb(136,136,136);border-width:1px">
<tbody>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;serialportutil.AbstractSerialCommand.setup()</font></td>
<td style="width:514px;height:15px">Setup/Config serial port here.</td>
</tr>
<tr>
<td><font color="#ff0000">&nbsp;serialportutil.AbstractSerialCommand.processCommand()</font></td>
<td>Override this method for you Purpose.&nbsp;</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;serialportutil.AbstractSerialCommand.addConsoleInputSupport()</font></td>
<td style="width:514px;height:15px">Support console input.</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;<span style="font-size:10pt;background-color:transparent">serialportutil.AbstractSerialCommand.addOutputStream(OutputStream)</span>
</font>
<div></div>
</td>
<td style="width:514px;height:15px">Add output stream ,can add several times,the serial output will redirect to each outputstream resgisted. when task done each output stream was closed.</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;<span style="font-size:10pt;background-color:transparent">serialportutil.AbstractSerialCommand.setSerialPortConf(SerialPortConf)</span>
</font>
<div></div>
</td>
<td style="width:514px;height:15px">Config serial port.</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;<span style="font-size:10pt;background-color:transparent">serialportutil.AbstractSerialCommand.setSerialPortConf(String, int, int, int, int)</span>
</font>
<div></div>
</td>
<td style="width:514px;height:15px">Config serial port by&nbsp;portname,speed,databit,stopbit,parityBit.</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;<span style="font-size:10pt;background-color:transparent">serialportutil.AbstractSerialCommand.setSerialPortTimePrefix(boolean)</span>
</font>
<div></div>
</td>
<td style="width:514px;height:15px">Set true, each line has a &nbsp;timestamp.&nbsp;</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;<span style="font-size:10pt;background-color:transparent">serialportutil.AbstractSerialCommand.setSerialPortCRAsLFCR(boolean)</span>
</font>
<div></div>
</td>
<td style="width:514px;height:15px">Set true, each '\n' will be replaced by '\r\n'.</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;serialportutil.AbstractSerialCommand.sendCommand(String, int, int)</font></td>
<td style="width:514px;height:15px">Send String command ,int delay (ms) ,int repeat times.</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;<span style="font-size:10pt;background-color:transparent">serialportutil.AbstractSerialCommand.sendCommand(String, int)</span>
</font>
<div></div>
</td>
<td style="width:514px;height:15px">Send String command ,int delay (ms)&nbsp;</td>
</tr>
<tr>
<td style="width:464px;height:15px"><font color="#ff0000">&nbsp;<span style="font-size:10pt;background-color:transparent">serialportutil.AbstractSerialCommand.sendCommand(int, int, int)</span>
</font>
<div></div>
</td>
<td style="width:514px;height:15px">Send int command ,int delay (ms) ,int repeat times.</td>
</tr>
<tr>
<td style="width:464px;height:31px"><font color="#ff0000">&nbsp;</font><span style="font-size:10pt;background-color:transparent"><font color="#ff0000">serialportutil.AbstractSerialCommand.sendCommand(int, int)<br>
</font>
<br>
</span>
<div></div>
</td>
<td style="width:514px;height:31px">Send int command ,int delay (ms)</td>
</tr>
</tbody>
</table>
<br>
Please&nbsp;reference&nbsp;<a href="https://sites.google.com/site/serialportsdk/showcase">ShowCase</a> for detail.<br>
<br>
</div>
