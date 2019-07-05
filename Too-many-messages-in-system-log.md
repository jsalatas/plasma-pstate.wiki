# The Problem
As mentioned in [issue #16](https://github.com/jsalatas/plasma-pstate/issues/16) the widget generates too many entries in the system log, which might not be acceptable for some users. 

## Cause of the problem
The cause of the problem lies in libsmbios and the related kernel module implementation (dell_smbios) which requires root access for reading the current thermal settings in Dell's laptops that support it.

# Proposed solution
## Non-Dell Hardware

**Notice**: master branch now contains the "use sudo for reading values" setting. If you are using that code, which will be included in all releases starting from 1.0.6, you just need to uncheck that setting.
see commit: [490ab4c](https://github.com/jsalatas/plasma-pstate/commit/490ab4c7613c87a50d12b26dbb732b55bd78b9e8)

If you don't own a Dell laptop that supports Dell's Thermal Management Feature, the most straightforward way to get rid of these mesagges is to edit the file `contents/ui/main.qml` and just remove `sudo` from the [line 196](https://github.com/jsalatas/plasma-pstate/blob/0c48044a88ab4a10ab416f46b0e059eb7340ead1/gr.ictpro.jsalatas.plasma.pstate/contents/ui/main.qml#L196). Ie modify that line from 
````
property string commandSource: 'sudo /usr/share/plasma/plasmoids/gr.ictpro.jsalatas.plasma.pstate/contents/code/set_prefs.sh -read-all'
````

to 
````
property string commandSource: '/usr/share/plasma/plasmoids/gr.ictpro.jsalatas.plasma.pstate/contents/code/set_prefs.sh -read-all'
````
## Dell Hardware
If you own a Dell laptop that supports Dell's Thermal Management Feature, then a (tested) workaround is to create a setuid executable wrapper for the `set_prefs.sh` script as follows:

1. in directory `/usr/share/plasma/plasmoids/gr.ictpro.jsalatas.plasma.pstate/contents/code/` create a new file named `set_prefs.c` with the following contents
````
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <unistd.h>

int main()
{
    setuid( 0 );
    system( "/usr/share/plasma/plasmoids/gr.ictpro.jsalatas.plasma.pstate/contents/code/set_prefs.sh -read-all" );
    return 0;
}
````
2. compile it using the following command

````
gcc set_prefs.c -o set_prefs
````

and enable the setuid flag
````
chmod u+s set_prefs
````

3.  edit the file `contents/ui/main.qml` and modify [line 46](https://github.com/jsalatas/plasma-pstate/blob/c3bb44c0aebf57c72b33cccefd935b9d1d89ccba/gr.ictpro.jsalatas.plasma.pstate/contents/ui/main.qml#L46) from 

````
property var readCommand: (plasmoid.configuration.useSudoForReading ? 'sudo ' : '') + '/usr/share/plasma/plasmoids/gr.ictpro.jsalatas.plasma.pstate/contents/code/set_prefs.sh -read-all'
````

to 
````
property var readCommand: '/usr/share/plasma/plasmoids/gr.ictpro.jsalatas.plasma.pstate/contents/code/set_prefs'
````

