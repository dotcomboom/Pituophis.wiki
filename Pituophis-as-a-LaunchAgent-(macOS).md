This article was written to aid whoever is considering to use Pituophis as a permanent Gopher server. That's great! Right now these instructions are specifically for OS X El Capitan or later (tested on macOS Mojave). Your server will run under your own user account whenever it is logged in, whether manually or automatically. This guide assumes that you already have Pituophis installed with all of its dependencies and are already able to run a server script.

# Server script
You should put your server script somewhere accessible, for example in your home directory. The best idea is to keep this accessible somewhere within your home folder for permissions oogly boogly.
In the simplest form, it can be like this. Your publish directory will be the default `pub/`.
```
import pituophis
pituophis.serve(host='127.0.0.1', port=7070, advertised_port=70)  # host should be set to whatever clients will connect to
```

Notice the actual port set to `7070`. This is important, because in most cases you will need to run the script as root in order to host a server on ports below port 1024. We're hosting it on a higher port because then we can use macOS's built in firewall to reroute port 70 to port 7070.

# Port forwarding
In order to reroute port 70 to port 7070, put this command in a terminal window.
```
echo "
rdr pass inet proto tcp from any to any port 70 -> 127.0.0.1 port 7070
" | sudo pfctl -ef -
```
[More information in this StackOverflow thread.](https://apple.stackexchange.com/a/248064) **Please note that this might remove other pf firewall rules.**
# The plist
You will need to create a new file in `~/Library/LaunchAgents`, where ~ represents your home folder. In my case this is `/home/eric`. Mine is `pituophis.plist`.

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>pituophis</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/python3</string>
        <string>/Users/eric/gopher_server.py</string>
    </array>
    <key>WorkingDirectory</key>
    <string>/Users/eric/</string>
    <key>StandardErrorPath</key>
    <string>/Users/eric/gopher_server.error</string>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

Notice the `/usr/local/bin/python3`. In *most* cases, your build of Python 3 will be here, but if it's somewhere else, or you want to use an isolated interpreter, you'll be able to change that. You can change `/Users/eric/gopher_server.py` to where your server script is, just make sure you change the working directory, `/Users/eric/` as well to match that parent directory so it can find your publish directory. You can change `/Users/eric/python_script.error` to wherever you want launchd-related error logs to go.

(Side note: using `~` will not work.)

And that's about it! When you restart and login, your server will (hopefully) run. If you need to troubleshoot, I'd recommend the utility [LaunchControl](http://www.soma-zone.com/LaunchControl/), which will help you figure out why your LaunchAgent isn't running and quickly reload it without restarting.