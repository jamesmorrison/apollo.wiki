## Prerequisits

Before you begin, you'll need to install:

* Vagrant
* VMware / VirtualBox

### Vagrant Setup

You'll need to [download Vagrant here](https://www.vagrantup.com/downloads.html) and run the setup process.

### VMware / VirtualBox Setup

Per the [Vagrant documentation](https://www.vagrantup.com/docs/providers/), using VMware is better than VirtualBox - `If you are using Vagrant for any real work, VMware providers are recommended since they're well supported and generally more stable and performant than VirtualBox.`

However, VMware is a paid product; and Vagrant requires the VMware plugin (another separate purchase) to use with Vagrant. If you're just experimenting at this point, VirtualBox is the more cost effective option; but won't be as performant as VMware.

* VMware can be [downloaded here](http://www.vmware.com/products/fusion/fusion-evaluation.html)
* Virtual Box can be [downloaded here](https://www.virtualbox.org/wiki/Downloads)

## Setup Apollo

* Open Terminal (or your preferred editor)
* Type `cd ~/ && git clone https://github.com/jamesmorrison/apollo.git && cd apollo && vagrant up`
* Put the kettle, this will take a little while..

## Using Apollo

Once the installation is complete, you'll see a `sites` folder has been created in the `apollo` directory. Create a new folder here using the domain name you want to use, for example `site.dev`. This folder is linked with Apollo and requests to http://site.dev will look to the `site.dev` folder for the content to load.

_Note: You must configure your hosts file to point `site.dev` to `10.10.10.10` before this will work_

## Configuring Hosts

Vagrant has a plugin for updating your hosts file. This is a good option for simple sites, but this won't work without manual additions for sub-domains, for example where you're running WordPress Multisite.

[Dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html) is an excellent alternative option here; it can be configured to route all `{site}.dev` traffic to this Vagrant box.

[This guide](https://passingcuriosity.com/2013/dnsmasq-dev-osx/) outlines the necessary steps to configure Dnsmasq. The **only** key change is that the line `address=/dev/127.0.0.1` that needs to be added to `/usr/local/etc/dnsmasq.conf` should be changed to `address=/.dev/10.10.10.10` - this is the IP for Apollo.