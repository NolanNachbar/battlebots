# Program # 6
Name:  
Cosc 5730 or 4730

Description:  (how to run the program, phone/emulator screen size, android version ie 10.0)
To run the app, clone the repo and open the app directory in Android Studio. If the app doesn't automatically configure, click the add configuration button on the top of the Android Studio window, click edit configuration, and click on the Android app. Change the module from to mp_program4-NolanNachbar.app.main. Wait for the app gradle to configure, setup the device emulater, and build the app. The app should run from there.

I used a pixel 8 pro API 35 simulator with a 6.7" screen in portrait mode for developing the project.

Note: To get the grade to build on the lab computers, I had to modify the build.gradle to 

// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    id 'com.android.application' version '8.5.1' apply false
    id 'com.android.library' version '8.5.1' apply false
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
This will change the compatible gradle version to 8.5.1 from the more up-to-date 8.6.0. 

##  To run the app:
Running the server, server takes at least 1 parameters which is the number of players.

java -jar BatBot161.jar  2  
  starts it up with 2 players

running the client jar  parameters are hostname and port number.  
  the port is always 3012, localhost if you are running on the same machine.
java -jar strafe.jar localhost 3012


for teams you need an extra parameter, the number of players per team.
  2 teams of 2 players
java -jar BatBot161.jar  4  2
  2 teams, where it's 3 on one team and 1 on the second is
java -jar BatBot161.jar  4  3  


When you run the app, first make sure the battle is setup in terminal. You can then press the start battle button and the app should join the battle. You can move with the joysticks, fire with the fire button, scan with the scan button, and send noop with the noop button.

Anything that doesn't work:
The movement, scan, noop, and firing work but I haven't been able to make hunt mode actually functional. 
