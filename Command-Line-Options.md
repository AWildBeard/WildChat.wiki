## WildChat Man Page - COMMAND LINE OPTIONS


#### Base Command Execution Pattern: 
    wild-chat.sh 

-- OR --

    java -jar /path/to/WildChat/WildChat.jar

#### Available Options

    --no-debug
        This option specifices the program to run 
        without outputting debug information to the screen.
        By default debug information is show to the screen.

        Ex. 
            wild-chat.sh --no-debug


    --channel=$STREAMER
        Where $STREAMER is the name of the channel
        (usually the streamers name) you wish to join.
        This option specifies to the program to 
        join the specified streamers channel on launch.

        Ex.
            wild-chat.sh --channel=$STREAMER


Please note that it is possible to chain these options together, so

    wild-chat.sh --no-debug --channel=$STREAMER

Is just as valid as 
   
    wild-chat.sh --channel=$STREAMER --no-debug

