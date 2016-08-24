### This is an quick start guide to creating a command in the Netbeans IDE.

**1** Open the project in Netbeans.  
**2** Navigate to the package called: com.Shadersoft.UniverseMG.Commands.  
**3** Create a new java class called "Command_\<command\>" where \<command\> is your command name.  
The code should now look like this:
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package com.Shadersoft.UniverseMG.Commands;

/**
 *
 * @author Shadersoft
 */
public class Command_examplecommand {

}
```

**4** Make the command implement the interface UMGCommand, by adding `implements UMGCommand` after your class name.
Your code will get an error, resolve this by pressing on the error sign at your line and choosing `implement all abstract classes`.

Your code now looks like this: 
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package com.Shadersoft.UniverseMG.Commands;

import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;

/**
 *
 * @author Shadersoft
 */
public class Command_examplecommand implements UMGCommand {

    @Override
    public boolean onCommand(CommandSender cs, Command cmnd, String string, String[] strings) {
        throw new UnsupportedOperationException("Not supported yet."); //To change body of generated methods, choose Tools | Templates.
    }

}
```

**5** Now simply rename all the arguments of the `onCommand` method.  
rename `CommandSender cs` to `CommandSender sender`.  
rename `Command cmnd` to `Command cmd`.  
rename `String string` to `String label`.  
rename `String[] strings` to `String[] args`.  
  
Your code should now look like this:  
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

package com.Shadersoft.UniverseMG.Commands;

import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;

/**
 *
 * @author Shadersoft
 */
public class Command_examplecommand implements UMGCommand {

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        throw new UnsupportedOperationException("Not supported yet."); //To change body of generated methods, choose Tools | Templates.
    }

}
```

**6** Refer to http://wiki.bukkit.org/Plugin_Tutorial for information about coding the command.  
**7** Register the command via the commandhandler by going to the main "UniverseMG.java" class in "com.Shadersoft.UniverseMG" and add the command by adding "commandList.put("\<command\>", new Command_\<command\>());".  
**8** Register the command via "plugin.yml" by going to the default package, navigating to "plugin.yml" and adding your command to the "commands" section.  
An example plugin.yml would look like this:
```
name: UniverseMG
version: 1.0
main: com.Shadersoft.UniverseMG.UniverseMG
authors: [Mafrans, SorryIm2Fresh, <yourname>] 
#Where "<yourname>" is your username, example: "Tobster"

commands:
    examplecommand:
        description: An example command.
```
**9** You're done! Compile the plugin with our Compilation Guide and go test the command!  