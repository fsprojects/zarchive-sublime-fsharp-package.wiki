# Logging


## Overview

FSharp logs events of `WARNING` severity and above
to the Sublime Text console,
and to a file located in
`Packages/.logs/FSharp.log`.


## Changing The Log File's Log Level

To have FSharp log events of different severities to its log file,
specify a log level name in
`Packages/.logs/FSharp`.

For example:

    $ echo "debug" > path/to/st/Packages/.logs/FSharp
    
Note that the console log
isn't affected by this configuration file.
