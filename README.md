```
███╗   ██╗███████╗████████╗██╗    ██╗ █████╗ ████████╗ ██████╗██╗  ██╗
████╗  ██║██╔════╝╚══██╔══╝██║    ██║██╔══██╗╚══██╔══╝██╔════╝██║  ██║
██╔██╗ ██║█████╗     ██║   ██║ █╗ ██║███████║   ██║   ██║     ███████║
██║╚██╗██║██╔══╝     ██║   ██║███╗██║██╔══██║   ██║   ██║     ██╔══██║
██║ ╚████║███████╗   ██║   ╚███╔███╔╝██║  ██║   ██║   ╚██████╗██║  ██║
╚═╝  ╚═══╝╚══════╝   ╚═╝    ╚══╝╚══╝ ╚═╝  ╚═╝   ╚═╝    ╚═════╝╚═╝  ╚═╝
```

`netwatch` is a tool to run a script when the network that macOS is connected to changes. It is intended to provide the ability to react to new DHCP provided information, such as the IP of the DNS server.

## Use cases

 - Adjust `resolv.conf` when the network changes and DHCP provides a new DNS IP.
 - Automatically trigger captive portals that don't pop up automatically.
 - Connect a VPN when it fails or when you leave your home/office, only for not-super-sensitive activity. It is probably not fast or thorough enough to use as a VPN kill-switch.

## System Requirements

Your system must support `scutil` which should include [every version of macOS](https://github.com/apple-oss-distributions/configd/blob/configd-24/scutil.tproj/scutil.c), though I haven't tested versions older than 10.7. You'll also need a non-ancient Bash, probably from HomeBrew or MacPorts.

## Installing

There is a HomeBrew tap available:
```
brew tap camjn/fixed
brew install netwatch
```

Or you can copy the files into place:
```
install bin/netwatch $YOUR_PREFIX/bin/netwatch
install etc/netwatchrc $YOUR_PREFIX/etc/netwatchrc
install local.netwatch.plist ~/Library/LaunchAgents/local.netwatch.plist
```

Then adjust the paths:

`grep -Fe '/usr/local' -l $YOUR_PREFIX/{bin,etc}/netwatch* | xargs sed -e 's|/usr/local|$YOUR_PREFIX|g' -i "" `

## Configuration

To configure netwatch for all users, edit the script at `$YOUR_PREFIX/etc/netwatchrc`.
To configure netwatch for your user only, create a script at `~/.netwatchrc`.
To disable individual netwatch scripts, remove the line that sources `~/.netwatchrc` from `$YOUR_PREFIX/netwatchrc`.

# cli options
`-c script` set the path to another script on the system rather than the default.
`-p parallelism_level` set the number of script instances that are allowed to run in parallel (default 1).

## Running

There is a launchd plist provided via HomeBrew or manual install, launchd will take care of running netwatch if you use it.
