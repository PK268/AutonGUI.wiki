# Setting up your program

> [!IMPORTANT]
> **In order to use this app, your program must already be using [OKAPI](https://github.com/OkapiLib/OkapiLib) configured with [PROS](https://pros.cs.purdue.edu/). Please configure this correctly first, before doing anything with the AutonGUI.**

> [!TIP]
> **It is recommend that you make a backup of your main.cpp in a separate file or on GitHub before proceeding. This is just incase you mix up files later on, your main.cpp could be erased.**

## 1. Adding your [GUIMARKER] to your autonomous() function.

In order for the AutonGUI to locate where to put the code that it generates, you need to put a line that says ```[GUIMARKER]``` inside of your autonomous() function in main.cpp.

### Example:

```c++
    /*
    * Runs the user autonomous code. This function will be started in its own task
    * with the default priority and stack size whenever the robot is enabled via
    * the Field Management System or the VEX Competition Switch in the autonomous
    * mode. Alternatively, this function may be called in initialize or opcontrol
    * for non-competition testing purposes.
    *
    * If the robot is disabled or communications is lost, the autonomous task
    * will be stopped. Re-enabling the robot will restart the task, not re-start it
    * from where it left off.
    */
    void autonomous()
    {
        //Any code that you need for RGB, velocity, or other things that don't actually move your robot.
        [GUIMARKER]
    }
```

## 2. Add path to file under "Source file" in the AutonGUI

![source](https://github.com/PK268/AutonGUI/assets/62524645/cc37a5cb-d313-420d-acb9-661ba3a84c09)

Click on the "open" button next to "Source file", and select your file. The path to your file should appear in the text box.