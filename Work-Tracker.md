# Work Tracker: 

## 09/22/2023 
    - Added Windows Event Log parsers for Log On and Log Off events (4624 and 4634)
    - Working on changing event variable syntax
    - Changed variable names
## 09/23/2023 
    - Added FailedLogonParse.ps1 (4625)         
    - Added SystemTimeChange.ps1 (4616) 
    - Added ShutdownLogParse.ps1 (41, 1074, 6006, 6008)
## 09/28/2023 
    - Renamed essential functions and .ps1 files
    - Restructed output path to "$home\Desktop\CLaPT_Output\" 
    - Added EventLogtamper.ps1
    - Added Conmtroller.ps1 that will invoke all available scripts and run them sequentially  
## 10/01/2023
    - Added SecurityGroupAccountManagement.ps1(4728, 4732, 4756)
    - Added UserLockout.ps1 (4740)
    - Rewrote EventLogtamper.ps1 to include System event ID 104
    - Added LogonTypes.ps1 to parse Event 4624 with additional information

