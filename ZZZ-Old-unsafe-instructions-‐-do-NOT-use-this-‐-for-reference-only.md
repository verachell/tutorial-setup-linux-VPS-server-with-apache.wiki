## Don't use this particular page of instructions, they are for reference only
Q: Why are they still here?

A: I like to document everything, just in case I need to go back to it again. If I could find a way to hide this page from public view, I would.

These instructions worked out fine on 1 of the hosts I was testing out, but not on the other - they weren't compatible with certbot when called with the --apache flag. After troubleshooting, I found a safer way to do it, and that's the way I've included in the main documentation. These unsafe instructions **COULD RESULT IN COMPLETE BORKING OF APACHE**. The only way I was able to recover from this was to uninstall and reinstall Apache(!)

Instead, simply create 1 virtual host just for port 80, not a second one with 443 as well.

You shouldn't even still be reading this!

### Bad instructions for creating virtual hosts on Apache 
In Apache, there will be a default host and a virtual host. You'll need to add 2 virtual hosts for each domain name - 1 virtual host at port 80 for http connections and another at 443 for https connections. So 2 domains = 4 virtual hosts on Apache.

Delete the existing virtual host at port 80, if it lets you do that, and create a new virtual host. If not, go to edit it.

Then on this virtual host, under the Virtual Server Details subheading, enter the details:

* address: example.com
* port: 80
* document root: use the interactive file selector to pick the /home/newuser/public_html/example directory
* server name: example.com

then click Save