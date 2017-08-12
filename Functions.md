## sw($name,$action='toggle',$info='')
### Switches a switch on or of. 
$name = name of the device, or array of devices 
$action = 'On', 'Off'. Of none provided toggle is used.  
$info = extra text to sent to the logfile  
### Example:  
`sw('lighthall','Off');`  
`sw(array('lighthall','lightupstairs'),'Off');`  
## sl($name,$level,$info='')
### Example:  
## ud($name,$nvalue,$svalue,$info="")
### Example:  
## setradiator($name,$dif,$koudst=false,$set)
### Example:  
## double($name,$action,$comment='',$wait=1500000)
### Example:  
## telegram($msg,$silent=true,$to=1)
### Example:  
## lg($msg)
### Example:  
## ios($msg)
### Example:  
## sms($msg)
### Example:  
## checkport($ip,$port)
### Example:  
## pingport($ip,$port)
### Example:  
## RefreshZwave($node)
### Example:  
## Zwavecancelaction()
### Example:  
## ZwaveCommand($node,$command)
### Example:  
## ControllerBusy($retries)
### Example:  
## convertToHours($time)
### Example:  
