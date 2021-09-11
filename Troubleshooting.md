As with all things technical, unexpected problems crop up from time to time.  They are documented here with the recommended solution.

# Server
Problems running and configuring the .Net server API code.

## Problem: Unable to Connect to Web Server 'IIS Express'
Upon clicking the play button in Visual Studio (labeled 'IIS Express') with the target project being SongtrackerPro.Api, a dialog box reading "Unable to connect to web server 'IIS Express'" appears and the API web server does not start.

### Solution: Regenerate launchSettings.json
1) Shut down Visual Studio.
2) Delete the file 'launchSettings.Json' located in the 'Properties' folder for the project SongtrackerPro.Api.
3) Start Visual Studio and load the solution.
4) Click the play button (labeled 'IIS Express'). This time it should work.
5) Note the localhost port it is now running on, **it will be different now.**
6) Update the **apiUrl** value in the appConfig.js file of the **Web** code base to be the new url.

