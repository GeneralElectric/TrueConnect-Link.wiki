Install and setup of TrueConnect-Link on a Windows server is fairly straightforward, a number of pre-compiled executables are available under the [latest release](https://github.com/GeneralElectric/TrueConnect-Link/releases) which can be installed on the server that has access to the data. If there are no binaries for the environment you are deploying to, one can be built on site, see [Open Source Build](Open-Source-Build)

Once you have your executable "TrueConnectLink.exe" it needs to be setup to work on that server and configured to collect files and send them to Predix via TrueConnect.

TrueConnect-Link keeps a record of all its activities in the form of a log file. Modern Windows operating system programs are not allowed to create or modify files inside the "Program Files" directory, for this reason we normally install TrueConnect-Link in the "Program Data" directory.

        C:\ProgramData\TrueConnectLink\TrueConnectLink.exe

TrueConnect-Link can be executed in a number of different ways depending on how often data is transferred or if the software is integrated into a script.

*   [Auto](Auto) - This mode will run continually, finding all matching files in the configured location and uploading them to Predix. It will continue to check these locations at a configured interval.  
*   [One Time](OneTime) - This mode works like auto except that it terminates after all found files are uploaded.   
*   [Single File](SingleFile) - This mode is designed to work as a command line tool that will upload a single file to Predix.  

Most of these methods of execution will require a configuration file, you should have at least one supplied for each customer, if you don't or your configuration requires editing please refer to the [Configuration guide](ConfigurationGuide).

Now you are all set its a good idea to perform a [Network Test](NetworkTest) if this reports no problems then you are good to go.


