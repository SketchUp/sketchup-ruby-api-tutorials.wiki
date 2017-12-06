<!--
    Table of Content auto-generated with "Markdown Toc" extension for
    Visual Studio Code.

    https://marketplace.visualstudio.com/items?itemName=AlanWalk.markdown-toc
-->
<!-- TOC depthFrom:1 -->

- [Setting Up the Debugger](#setting-up-the-debugger)
  - [Preparing SketchUp](#preparing-sketchup)
  - [Preparing the IDE](#preparing-the-ide)
    - [Creating Launch Task](#creating-launch-task)
    - [Debug Configuration](#debug-configuration)
  - [Debugging](#debugging)

<!-- /TOC -->

# Setting Up the Debugger

This assumes you have the extension source code in it's own project directory and that you have configured SketchUp to [load the extension directly from that location](Development-Setup).

## Preparing SketchUp

In order to debug Ruby code that runs inside of SketchUp we need to configure the debugging communication between SketchUp and the IDE.

Fetch the debugger `dll`/`dylib` from our GitHub repository: https://github.com/SketchUp/sketchup-ruby-debugger

Follow the instructions in the [README](https://github.com/SketchUp/sketchup-ruby-debugger/blob/master/README.md) for where to install the debugger library. You need at least version 1.1.0.0 to be able to debug from Visual Studio Code.

## Preparing the IDE

Next we can set up Visual Studio Code.

Before continuing, make sure you have the Ruby extension for Code installed.

  ![](images/VSCode/VSCodeRubyExtension.png)

### Creating Launch Task

To allow Code to launch SketchUp in debug mode we need the assistance of a little launcher [task](https://code.visualstudio.com/docs/editor/tasks).

From the `Tasks` menu choose `Configure Tasks...`:

  ![](images/VSCode/VSCodeConfigureTask.png)

If you haven't created tasks for your project yet you will be prompted to do so:

  ![](images/VSCode/VSCodeCreateTasksJson.png)

Code will open a file `tasks.json` where can configure it to launch SketchUp in debug mode.

  ![](images/VSCode/VSCodeTasksJson.png)

```
{
  // See https://go.microsoft.com/fwlink/?LinkId=733558
  // for the documentation about the tasks.json format
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Debug SketchUp 2017",
      "type": "shell",
      "command": "open -a '/Applications/SketchUp 2017/SketchUp.app' --args -rdebug 'ide port=7000'",
      "windows": {
        "command": "&'C:/Program Files/SketchUp/SketchUp 2017/SketchUp.exe' -rdebug 'ide port=7000'"
      }
    }
  ]
}
```

You can more tasks if you need to test with multiple SketchUp versions.

### Debug Configuration

Now we configure the debug configuration for the project. Open the Debug  tab in VSCode:

  ![](images/VSCode/VSCodeDebugTab.png)

Add a configuration;

  ![](images/VSCode/VSCodeConfigureLaunch.png)

And pick the Ruby preset.

  ![](images/VSCode/VSCodeRubyLaunch.png)

Replace the content with the following:

  ![](images/VSCode/VSCodeLaunchJson.png)

```
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Listen for rdebug-ide",
      "type": "Ruby",
      "request": "attach",
      "cwd": "${workspaceRoot}/src",
      "remoteHost": "127.0.0.1",
      "remotePort": "7000",
      "remoteWorkspaceRoot": "${workspaceRoot}/src"
    }
  ]
}
```

## Debugging

Now you are ready to start debugging. Add breakpoints by clicking in the gutter of Code, left of the line numbers.

  ![](images/VSCode/VSCodeSetBreakpoints.gif)

Launch SketchUp by triggering the task; `Tasks > Run Task...`

  ![](images/VSCode/VSCodeLaunchDebugTask.png)

Pick the `Debug SketchUp 2017` task. If you are asked to scan the output, pick `Continue without scanning the build output.`.

SketchUp should now launch. Once it's done loading, activate the debugger from Code:

  ![](images/VSCode/VSCodeStartDebugging.png)

Return to SketchUp and use your extension. When the lines, where you set the breakpoints, are executed it will halt SketchUp. From there you can inspect variables and step through your code.

  ![](images/VSCode/VSCodeDebugging.gif)
