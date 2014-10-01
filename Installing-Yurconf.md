# How to install Yurconf Server

Yurconf Server is platform to manage and distribute configurations on your environment.
In addition to the Server components you will need to add necessary Configuration Processor packages.

Following sections describe how you would install the complete solution on different systems.

## ...on RedHat based system

The Yurconf Server distribution provides the RPM packages. There are two sets of packages (layouts) for different kinds of target users: standard and alternative.

The difference between the two layouts is a way where the components files get saved on a filesystem.

The standard layout should be fine for most of the users. But if the environment policies restrict where the applications can be installed, then alternative layout is the choice.

### Standard RPM Layout

This layout installs files in standard directories on linux file system. The configuration is stored in `/etc`, the binaries in `/usr/bin` and libraries go under `/usr/share/java`.

### Alternative RPM Layout

The alternative layout installs all the files within a single home directory. This is a relocatable package. By default, the installation root is `/opt/yurconf`, which can be changed for install.

## ...on Debian

## ...on other platforms

## ...into a WebContainer

# Installing Yurconf Client
