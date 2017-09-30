## WildChat Man Page - TROUBLESHOOTING

### Common problems:

* App doesn't start on Linux
    * This is usually the fault of dependencies being installed inproperly, or in the wrong order. Reinstall your dependencies, and if that doesn't work, submit a new [issue](https://github.com/AWildBeard/WildChat/issues/new).

* App doesn't start on Windows or MacOS.
    * Submit a new [issue](https://github.com/AWildBeard/WildChat/issues/new).

* I can't install wild-chat on Arch Linux using pacaur!
    * This is a know issue, and has been determined to not be the fault of wild-chat. The recommended tool to use on Arch Linux for installing this program is yaourt. This includes updating wild-chat.

### Getting debug information:

* From your terminal on a Linux machine use the command 
      wild-chat.sh *WITHOUT* the --no-debug option to 
      receive debug output to the screen. From there use
      your BASH capabilities to direct the output to a file
      or take screenshots. Or _**if you use the standalone .jar
      file see the MacOS section below**_.

* On Windows launch the standalone .jar file from the
      the command prompt without the --no-debug option to
      receive debug output

* On a MacOS machine launch the standalone .jar file
      from the terminal without the --no-debug option to 
      receive debug output. Use bash redirection commands
      to redirect the output to a file or take a screenshot!