* Download RetroMCP from the [Releases](https://github.com/MCPHackers/RetroMCP-Java/releases) tab or get the latest artifact from [GitHub Actions](https://github.com/MCPHackers/RetroMCP-Java/actions) and place the JAR file in the folder you wish to decompile Minecraft into (e.g. in Documents/MyMod folder).
* Run RetroMCP by double clicking on the JAR file or by launching it in terminal with `java -jar`<br>
If launched by the former method, a GUI should automatically show up. For the latter method, a console-based interface will show up.
* Run the `setup` task
  * If you are using the console interface, select the desired version using `setup` command<br>
If no arguments are provided, RetroMCP will show the list of available versions, but you can also specify one of existing versions to skip it.
  * If you are using the GUI, select the desired version in the top right corner
* After that, you're ready to decompile Minecraft.
  * In console, run the `decompile` command
  * In the GUI, click the button that says "Decompile" in the top left corner
* It's done. You can open `workspace` in eclipse or `workspace/Client/Client.iml` and `workspace/Server/Server.iml` if you're using IntelliJ. If `workspace` folder is not created, see below.

In RetroMCP-Java versions post release v1.0, workspaces are not created automatically. This is done for portability reasons. The `minecraft_client` and `minecraft_server` folders can be imported as projects into an existing workspace. You can also create a `workspace` folder for Eclipse and import them that way.

Refer to the [FAQ](https://github.com/MCPHackers/RetroMCP-Java/wiki/FAQ) for any issues that may occur.