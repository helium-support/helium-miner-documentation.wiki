* [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) - Useful for connecting through SSH or Serial connections for most hotspots
* [PortChecker](https://portchecker.co/) - Validate you have sucessfully opened port 44158 on your router
* [Helium Miner Log Analyzer](https://github.com/inigoflores/helium-miner-log-analyzer) Great tool for analyzing your logs 
    * Example Output:
    ```
	Using logs in folder /home/pi/hnt/miner/log/ 

	General Witnesses Overview
	----------------------------------
	Total witnesses                   =   263
	Succesfully delivered             =   225 (85.55%)
	Failed                            =    38 (14.45%)
	├── Max retry    =   38 (14.45%)
	└── Crash/reboot =    0     (0%)

	Max Retry Failure Reasons
	----------------------------------
	Timeout                           =    29 (11.03%)
	Not Found                         =     1  (0.38%)
	Other challenger issues           =     8  (3.04%)

	Challengers
	----------------------------------
	Not Relayed                       =   244 (92.78%)
	Relayed                           =    19  (7.22%)
	Unknown Relay Status              =     0     (0%)
    ```