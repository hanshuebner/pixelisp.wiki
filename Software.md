Pixelisp is written in Common Lisp, using the
[Clozure Common Lisp (CCL)](http://ccl.clozure.com/) compiler.  It is
self-hosted, which means that one can directly develop on the
Raspberry Pi.  The software can also be compiled and run on any other
system that is supported by CCL (macOS, Windows, Linux, FreeBSD),
without the hardware side of things, of course.

# A tour of the source code

This section documents the modules that consititute Pixelisp,
describing each source file.

## [color.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/color.lisp)

Colors may be specified to the text rendering system used by the
marquee module using CSS color names or hex RGB values.  This file
contains the `COLOR:PARSE` function that returns a raw color value to
be used by `SKIPPY` from a provided color name or RGB value.

## [events.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/events.lisp)

Through a simple, synchronous publish/subscribe mechanism, components
can register their interest in global system events.  This is used to
distribute messages from the modules to the web interface so that live
updates are possible.

## [logging.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/logging.lisp)

Pixelisp's logging is based on
[Nick Levine's cl-log library](http://www.nicklevine.org/cl-log/).
Logs are written to the standard output and the log/pixelisp.

## [messaging.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/messaging.lisp)

Pixelisp is based on a primitive agent system that facilitates
communication between the various processes that implement the
system's functionality (i.e. display handling, web server, remote
control reader...).  Agents are CCL processes which have a
[mailbox](https://github.com/deadtrickster/safe-queue) that can be
used to send messages to it.  The name of each agent must be globally
unique as it is used to address messages.

## [storage.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/storage.lisp)

User settings are saved to the file system using the
[CL-STORE](https://common-lisp.net/project/cl-store/) serialization
library.  Higher-level modules register their configuration parameters
using the `STORAGE:DEFCONFIG` function.  The storage agent (`:STORE-SNAPSHOT`)
automatically saves configuration variable changes to the file system
and restores them when the system is started.  Flushing is performed
at regular intervals (5 seconds) and done only when some configuration
variable has changed since the last snapshot was written.

## [marquee.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/marquee.lisp)

Text rendering to the Game Frame display is performed using a font
atlas image which contains the pre-rendered images for all characters.
A map from character to x offset and width in the font atlas image is
used to describe the part of the atlas that constitutes a certain
character.

## [display.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/display.lisp)

The display handling code converts GIF images to the frame buffer
format required by the daisy-chained LEDs connected to the SPI
interface of the Raspberry Pi.  Reading of animated GIF files is done
with the help of
[Zach Beane's SKIPPY library](http://www.xach.com/lisp/skippy/).

The LEDs are connected like this:

    SPI
     |
     X-X-X-X-X-X-X-X-X-X-X-X-X-X-X-X
                                   |
     X-X-X-X-X-X-X-X-X-X-X-X-X-X-X-X
     |
     X-X-X-X-X-X-X-X-X-X-X-X-X-X-X-X
                                   |
     X-X-X-X-X-X-X-X-X-X-X-X-X-X-X-X
     |
     ...

Therefore, the `DISPLAY:IMAGE-TO-LEDS` function needs to treat even
and odd rows differently.

After a frame was sent to the SPI device for display on the game
frame, it is also published using the
[publish/subscribe mechanism](https://github.com/hanshuebner/pixelisp/blob/master/src/events.lisp)
so that the web interface can display the same data as is shown on the
Game Frame.

Display handling is performed by the `:DISPLAY` agent which accepts
the following messages:

<table>
<tr><th style="width: 25%">Message</th><th style="width: 75">Action</th></tr>
<tr><td><tt>:QUIT</tt></td><td>End the agent</td></tr>
<tr><td><tt>:SET-ANIMATION</tt></td><td>Set the current animation, which must be a <tt>DISPLAY:ANIMATION</tt> instance.  GIF files can be loaded into a <tt>DISPLAY:ANIMATION</tt> instance using the <tt>DISPLAY:LOAD-GIF</tt> function.</td></tr>
<tr><td><tt>:SET-FRAME-BUFFER</tt></td><td>Set the current display to a single, non-animated frame buffer image.  This is used by the clock.</td></tr>
<tr><td><tt>:BLANK</tt></td><td>Switch all pixels off (black).</td></tr>
</table>

## [app.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/app.lisp)

Pixelisp supports the an application abstraction that controls which
of the functionalities own the LED display at any one time.  All
applications are initialized at system start time, but they are
stopped.  They are then started and stopped again by the controller
agent (see below).

Each application is an agent which has its agent function wrapped by
the `APP:WRAP-APP` function.  This function waits for the application
start, which is initiated in the function `APP:START` that is called
by the controller agent.  When the current app should be stopped
again, the controller calls the `APP:STOP` function.

All applications start in the stopped state, in which they wait for
the `APP:*CURRENT-APP*` special variable to be set to their own name.
The waiting is performed using `CCL:PROCESS-WAIT`.

Stopping of applications is implemented by raising the `APP:STOP`
signal in the agent thread.  The handler for this thread, which is
established in the `APP:WRAP-APP` function described above, sets
`APP:*CURRENT-APP*` to `NIL`.  It is then in the stopped state again,
waiting to be restarted like previously described.

Applications can perform actions when they are started and stopped as
follows:  Stopping is implemented by raising the `APP:STOP` condition,
which can be intercepted by `CL:HANDLER-BIND`.  It should not be
handled by a non-local exit as that'd cause the system to hang.  When
a application goes from the stopped to the start state, the wrapper
function invokes the `APP:START` restart if it has been established by
the application.

## [clock.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/clock.lisp)

The clock application uses GIF versions of the original LEDSEQ clock
images to display one of five different clock styles.
[SKIPPY](http://www.xach.com/lisp/skippy/) is used to compose the
clock face out of the numbers contained in the clock face images.
HTTP handlers are provided to set the current clock style as well as
render the current time as GIF, to be displayed in the web interface.

Style | 1 | 2 | 3 | 4 | 5
----- | --- | --- | --- | --- | --- 
 | ![image](img/clock-1-preview.gif) | ![image](img/clock-2-preview.gif) | ![image](img/clock-3-preview.gif) | ![image](img/clock-4-preview.gif) | ![image](img/clock-5-preview.gif)

## [gallery.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/gallery.lisp)

The gallery application displays GIF animations in a rotating cycle.
A playlist can be set up which defines which from the available
animations is displayed on the Game Frame.  When no playlist has been
defined, all available animations are displayed in random order.

Each animation is shown for 15 seconds.

Animations are played back with adjustable frame rates.  The factor by
which the original frame rate is increased or reduced is determined by
the `GALLERY:CHILL-FACTOR` configuration variable, which can be
adjusted through the web interface.

## [controller.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/controller.lisp)

The controller is responsible for alternating between the clock and
the animation display.  It also handles the power on/off events that
can be generated by the web interface or the IR remote control.

It follows a fixed cycle of 45 seconds of gallery display and 15
seconds of clock display, which cannot yet be changed or configured.

## [remote-control.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/remote-control.lisp)

The `:REMOTE-CONTROL` agent connects to the lircd server that performs
the reading of the IR remote control.  All keys that are pressed on
the remote control toggle the Game Frame power between on and off.

## [alerter.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/alerter.lisp)

The alerter displays scrolling text messages using the `MARQUEE`
module.  It pauses the currently running application to display the
message, then resumes it.  Alerts are sent through http using the
`/alert/set` endpoint.  They can either auto-terminate after the
message has been displayed one or more times, or they can be canceled
using the `/alert/cancel` endpoint.

## [sse.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/sse.lisp)

Live updates of the web interface from the Pixelisp server are sent
using
[Server Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events).

## [web-frame.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/web-frame.lisp)

The Game Frame display is mirrored to the home page of to the web
interface using SSE as the communications mechanism.  Frames that are
displayed on the LED matrix are also sent to all connected web
clients.
[JavaScript code](https://github.com/hanshuebner/pixelisp/blob/master/html/js/home.js#L7)
is used to decode the LED framebuffer format and update the CSS colors
of the mirror display.

## [handlers.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/handlers.lisp)

The `:HANDLERS` package implements the web interface of Pixelisp.  The
client side uses [Bootstrap](http://getbootstrap.com/css/) and
[jQuery](https://jquery.com/) as well as a bunch of extension modules:

* [Bootstrap Slider](http://seiyria.com/bootstrap-slider/)
* [Bootbox](http://bootboxjs.com/) modal dialogs
* [jquery.idle](https://github.com/kidh0/jquery.idle) user inactivity detection

A trivial macro named `DEFINE-MAIN-PAGE` is used to automatically
build the web interface menu from the list of defined "Main" pages.
In addition to the main pages, there is a "System" submenu which
contains the latest log file entries and the current (Lisp) process
list.  The menu bar shows a power icon ![image](img/power.gif) which
toggles the power of the display.

## [webserver.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/webserver.lisp)

The `:WEBSERVER` agent starts the
[Hunchentoot](http://weitz.de/hunchentoot/) http server and shuts it
down when the agent system is stopped.  A custom
`HUNCHENTOOT:ACCEPTOR` subclass is used to make the web server log
using `CL-LOG` like the rest of the system.

## [server.lisp](https://github.com/hanshuebner/pixelisp/blob/master/src/server.lisp)

The main agent of the system is called `:SERVER` and it starts all the
other agents that constitute the Pixelisp system.  It also implements
the main entry point of the system that is used when it is compiled to
an image using [Buildapp](http://www.xach.com/lisp/buildapp/).
