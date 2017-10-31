# Setting up Dnsmasq for Apollo on OS X

This guide illustrates how to setup and configure Dnsmasq on **OS X** for Apollo.

It is assumed that there is only one instance of Apollo running, this is using the default `10.10.10.10` IP (if you haven't altered the `Vagrantfile` it is), and that you're wanting to use `.dev` for all sites.

If these assumptions are incorrect, you'll need to adjust values accordingly.

## Is Dnsmasq Installed?

To check if you have Dnsmasq installed, in Terminal enter this command `dnsmasq -v` - if you get a message saying a version e.g. `Dnsmasq version 2.76` skip to the [configuring Dnsmasq](#) section.

## Homebrew

The easiest way to install Dnsmasq is via [Homebrew](https://brew.sh/) - essentially this is a package manager for OS X.

To check if you have Homebrew installed, in Terminal enter this command `brew -v` - if you get a message saying a version e.g. `Homebrew 1.3.6` skip to the [configuring Dnsmasq](#) section.

If you see a message saying `brew: command not found`, you don't have Homebrew installed; run this command in Terminal to install it: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

## Installing Dnsmasq

Now you have Homebrew installed, run this command in Terminal to install it: `brew install dnsmasq`

The installation process will output several commands that you can use to start Dnsmasq automatically with a default configuration. I used the following commands but you should use **whichever commands `brew` tells you to**:

```
# Copy the default configuration file.
cp $(brew list dnsmasq | grep /dnsmasq.conf.example$) /usr/local/etc/dnsmasq.conf
# Copy the daemon configuration file into place.
sudo cp $(brew list dnsmasq | grep /homebrew.mxcl.dnsmasq.plist$) /Library/LaunchDaemons/
# Start Dnsmasq automatically.
sudo launchctl load /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
```

## Configuring Dnsmasq

Now that you have Dnsmasq installed and running, it’s time to configure it! The configuration file lives at `/usr/local/etc/dnsmasq.conf` by default, so open this file in your favourite editor. e.g. `nano /usr/local/etc/dnsmasq.conf`

One the many, many things that Dnsmasq can do is compare DNS requests against a database of patterns and use these to determine the correct response.

We'll use this functionality to match any request which ends in .dev and send 127.0.0.1 in response. The Dnsmasq configuration directive to do this is very simple:

```
address=/dev/10.10.10.10
```
**NOTE: You may need to change `dev` and / or `10.10.10.10` if you're doing this for multiple instances of Apollo**

Insert this into your `/usr/local/etc/dnsmasq.conf` file (I did this at the very end of the file so you can find these entries easily later) and save the file.

You probably need to restart Dnsmasq to get this change acknowledged. Restarting Dnsmasq is the same as any other service running under `launchd`:

```
sudo launchctl stop homebrew.mxcl.dnsmasq
sudo launchctl start homebrew.mxcl.dnsmasq
```

## Configuring OS X

Ok, so we have Apollo and Dnsmasq installed; the next step is to get OS X configured to process entries ending `.dev`.

OS X allows you to configure additional resolvers by creating configuration files in the `/etc/resolver/` directory. This directory probably won’t exist on your system, so your first step should be to check if it exists by entering this command in Terminal: `ls -la /etc/resolver`.

If the response is `No such file or directory` you'll need to create the directory; enter this in Terminal: `mkdir /etc/resolver`

Now you'll need to create a new file in this directory for each resolver you want to configure - most likely in this case only the one.

Each resolver corresponds – roughly and for our purposes – to a top-level domain like our dev. There a number of details you can configure for each resolver but I generally only bother with two:

- the name of the resolver (which corresponds to the domain name to be resolved); and
- the DNS server to be used.

Create a file called `dev` in the `/etc/resolver/` directory and add this to it: `nameserver 127.0.0.1` e.g. `nano /etc/resolver/dev`

Here `dev` is the top-level domain name that we’ve configured Dnsmasq to respond to and 127.0.0.1 is the IP address of the server to use to lookup where `.dev` should go. Note that this should be the `localhost` - the Dnsmasq configuration above took care of passing requests off to Apollo.

If you need to add more - e.g. for `.test` you'd need to add a file called `test` as you did for `dev`.

Once you’ve created this file, OS X will automatically read it and you’re ready to go.

## Testing Dnsmasq

It's been noted that in some cases these changes won't take effect immediately. A quick thing to do before we start testing is to restart Dnsmasq:

```
sudo launchctl stop homebrew.mxcl.dnsmasq
sudo launchctl start homebrew.mxcl.dnsmasq
```

To test that `.dev` requests are working, enter this in Terminal: `ping -c 1 i.did.a.thing.dev`

We're testing the IP that is returned for a request to `i.did.a.thing.dev` - this most likely isn't a real site in your Apollo sites folder but this doesn't matter - what we're looking for is a response that contains:

```
PING i.did.a.thing.dev (10.10.10.10): 56 data bytes
```

**Note:** if the IP returned is **not** `10.10.10.10` this didn't work - requests are not looking to your last system. This has cropped up occasionally, often the quickest way to resolve this is to restart your computer, and then try again.