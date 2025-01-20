# Robot Code Documentation
This is the section of the wiki dedicated to explaining what our code does and how it works, along with any potential issues/solutions that go along with it. This will be divided into several categories and categories will contain subcategories. 

As of now the current primary categories of our code are:
|**Category**    |**Description**                                                                                                                        |
| --------       | -------                                                                                                                               |
| Subsystems     | _The commands and code that largely build up specific chunks of robot functions and code_                                             |
| Commands       | _The code that causes specific actions of the robot to function, easily importable into subsystems and the fundamental robotPeriodic_ |
| Live TeleOp    | _The code made up of specific commands and subsystems that the robot driver can use to drive and operate the robot_                   |
| Live Auton     | _The specific subsystems and commands that build up the autonomous structure and function of the robot_                               |
| Constants      | _Specific variables used in the code that never change, used for many different purposes across the robot's code, hence "Constants"_  |
| RobotContainer | _??????_                                                                                                                              |

# Formatting of Pages
For reference, pages will be structured like this:
## Code Snippets
Lines 1-26:
```
public class MessagePrinter {

    public static void printMessage(String textString, boolean yesOrNo) {
        // Print the message
        System.out.print(textString);
        
        // Append "TRUE" or "FALSE" if the flag is set
        if (yesOrNo) {
            System.out.print(" TRUE");
        } else {
            System.out.print(" FALSE");
        }

        // Move to the next line after printing
        System.out.println();
    }

    public static void main(String[] args) {
        // Example usage
        String textString = "Hello, Java!";
        boolean yesOrNo = true;

        printMessage(message, yesOrNo); // Output: Hello, Java! TRUE
        printMessage(message, false);     // Output: Hello, Java! FALSE
    }
}
```

## Code Explanations
Line 21: `boolean yesOrNo = true;` = Sets the value of boolean **yesOrNo** to **true**

## Code Parameters
| --------     | --------                                               | --------   |
| textString   | _The message to write_                                 | _String_   |
| yesOrNo      | _Whether or not to add a True/False string to the end_ | _Boolean_  |

## Potential Issues
* 1. No way to define what the Boolean **yesOrNo** value is without changing the code directly
* 2. Same issue with the String **textString**

## Potential Solutions
1. Create an input for the Boolean in the terminal to decide what value
2. Create an input for this String as well

# Other Things
All listed directories are subdirectories of _src/main/java/frc/robot_ unless otherwise mentioned