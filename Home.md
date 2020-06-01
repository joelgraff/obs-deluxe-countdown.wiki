# Getting Started

## Python Prerequisites

Python must be installed on your system for OBS to work.  If it isn't you'll get a message telling you the python script you've selected is "not available".  Be sure to install Python from [https://www.python.org] if it isn't already installed.

After installing Python, click on the "Python Settings" tab in the OBS Scripts dialog and browse to the location of the Python install. The location varies by platform. For example, on Windows, it's often in the user's director under AppData\Local\Programs\Python36.

Once the proper location is selected, you may need to restart OBS for the change to take effect. The properties panel, however, should now populate for the script.

***

### Windows Users:
OBS on Windows requires a specific version of Python to run Python scripts.  At present, this is Python v3.6.  The last available compiled release may be found here:
[https://www.python.org/downloads/release/python-368/](https://www.python.org/downloads/release/python-368/)

Be sure to check the OBS scripting wiki for details on the currently supported version of Python here:
[https://obsproject.com/docs/scripting.html](https://obsproject.com/docs/scripting.html)

***

### OSX Users:
Python scripting under OSX and OBS has proven difficult for some users.  As such, it may not be possible to run Pytohn-based scripts on OSX without effort.  Please visit the [OBS Mac Support forum](https://obsproject.com/forum/list/mac-support.33/) for further support.

***

## Install

Clone or download an archive of the latest release and extract into a folder of your choosing.  There is a scripts-specific folder for OBS installations which is platform dependent, but it is not required for loading scripts.

One the script file has been downloaded, start OBS and open the Scripts dialog from the menu (**Tools -> Scripts**)

From the Scripts dialog, click the "+" button at the bottom of the "Loaded Scripts" dialog to add a new script.

Navigate to the folder where deluxe_countdown.py is located and open the script file.  The script name will show up in the Loaded Scripts list at left.

## Create Sources

- Open OBS and in an empty scene, create a new source by clicking on the "+" icon at the bottom of the sources window:
- Add a "Screen Capture" source and click OK twice (you can turn the source off by clicking the eye icon).
- Add a Text source and name it "countdown".


Scene sources should look as follows:

[[https://github.com/joelgraff/obs-deluxe-countdown/blob/master/images/obs_countdown_sources.png]]

## Configure

To configure the script, select it in the Loaded Scripts window at left.  The configuration options will appear as follows:

[[https://github.com/joelgraff/obs-deluxe-countdown/blob/master/images/obs_scripts_configure.png]]

***

#### Clock Type

Duration - Countdown a specific amount of time from reset / now. 
Date / Time - Countdown from now toward a specifc date / time.

***

#### Format

Time output is formatted using the Python function `strftime()`.  Please refer to the documentation for details on formatting specifics. It should be noted that the format letter, 'd' has been overrode to provide custom behavior.  Finally, formatting codes are not case-sensitive.

Examples, given a time of 3 days, 2 hours, 15 minutes, and 5 seconds:


<table><tr>
<td><b>Format</b></div></td>
<td><b>Result</b></td>
</tr><tr>
<td>%d:%h:%m:%s</td>
<td>03:02:15:05</td>
</tr><tr>
<td>%h:%m:%s</td>
<td>02:15:05</td>
</tr><tr>
<td>%-d:%-h:%-m:%s</td>
<td>3:2:15:05</td>
</tr><tr>
<td>%-d days, %-h hours, %-m minutes, %s seconds</td>
<td>3 days, 2 hours, 15 minutes, 05 seconds</td>
</tr>
</table>

***

#### Round Up

Rounds time units up, rather than down.

Examples:

```
Format:   %h:%m
Time:     5 hours, 43 minutes, 10 seconds
Output:   05:44

Format   %m:%s
Time:    0 minutes, 0 seconds
Result:  00:01
```

***

#### Hide Zero Units

Hide time units which have a value of 0.  Useful for more verbose time formats.

Example:

Format: `%H hours, %-M minutes, %S seconds`

Time: `12:03:00`

Result: `12 hours, 3 minutes`

_Note: Use the hypen '-' in the format string to hide leading zeros in single-digit time units._

***

#### Duration

Timer counts down the specified time from the moment the time is entered or the timer is reset. Values may be an integer or floating point number in minutes or HH:MM:SS format.
```
 - 23.5        23 minutes, 30 seconds
 - 23          23 minutes
 - 23:45       23 minutes, 45 seconds
 - 23:45:15    23 hours, 45 minutes, 15 seconds
```
***

#### Date/Time

Timer counts down to the target date / time from the current date / time. Reseting the timer has no effect.

The date may be specified in MM/DD/YYYY format or the literal "TODAY" to ensure the current day's date is used. The time box indicates the target time in 12-hour or 24-hour format. 12-hour format must use "am" or "pm".
```
 - 3:15:00 am  3:15 in the morning
 - 15:45       3:45 in the afternoon
```
***

#### End Text

The text which replaces the timer when the countdown terminates or invalid values are entered.
Text Source

The text source which will be updated by the script. If you named a text source "countdown" (as in the tutorial above), it will appear in the dropdown list.


#### Reset Button

Click to reset the timer (duration timer only).
