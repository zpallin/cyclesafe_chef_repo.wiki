Instructions can be found [here](https://github.com/zpallin/cyclesafe_chef_repo/blob/master/install.txt).

amendments:
* for Vagrant, we do NOT want v1.7.2, we want v1.6.5 (happens to be most recent) other ones, same as in install file
* We’ll be focusing on cyclesafe_chef_repo, not cyclesafe_chef for now

This is complicated! Let’s break it down:

The components are:
* Chef
** Chef is a configuration management tool that you can use to basically code your system configurations up and develop it like software
* VirtualBox
** Runs a system-in-an-application!
* Vagrant
** Wrapper over VirtualBox that makes it really easy to deploy virtual machines
* CycleSafe Software
** The actual piece that’s being served

Chef is the recipe, virtual box is the plate, vagrant is the cook, CycleSafe is the food!
You write the recipe using chef
virtual box is what hosts the software
you feed your chef-recipe into vagrant and use it to deploy the virtual system
CycleSafe is our specific app!
