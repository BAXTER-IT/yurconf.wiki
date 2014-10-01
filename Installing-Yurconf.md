# How to install Yurconf Server

Yurconf Server is platform to manage and distribute configurations on your environment.
In addition to the Server components you will need to add necessary Configuration Processor packages.

Following sections describe how you would install the complete solution on different systems.

## ...on RedHat based system

The Yurconf Server distribution provides the RPM packages. There are two sets of packages (layouts) for different kinds of target users: standard and alternative.

The difference between the two layouts is a way where the components files get saved on a filesystem.

The standard layout should be fine for most of the users. But if the environment policies restrict where the applications can be installed, then alternative layout is the choice.

You install it typically by issuing the command:
```
sudo yum install yurconf-server
```
The package manager will try to resolve all necessary dependencies from the repositories (see below).

Most of required dependencies are collected in a repository:
`http://baxter.artifactoryonline.com/baxter/external-yum-repo`
You can add it via the entries in /etc/yum.repos.d/some.repo
```
[baxter-external] 
name=Repository with external opensource packages
failovermethod=priority
baseurl=http://baxter.artifactoryonline.com/baxter/external-yum-repo/
enabled=1
gpgcheck=0
skip_if_unavailable=False
```

### Standard RPM Layout

This layout installs files in standard directories on linux file system. The configuration is stored in `/etc`, the binaries in `/usr/bin` and libraries go under `/usr/share/java`.

Set up the repository in /etc/yum.repos.d/some.repo
```
[baxter-opensource] 
name=Baxter opensource packages
failovermethod=priority
baseurl=http://baxter.artifactoryonline.com/baxter/opensource-yum-repos/std/
enabled=1
gpgcheck=0
skip_if_unavailable=False
```

### Alternative RPM Layout

The alternative layout installs all the files within a single home directory. This is a relocatable package. By default, the installation root is `/opt/yurconf`, which can be changed for install.

Set up the repository in /etc/yum.repos.d/some.repo
```
[baxter-opensource] 
name=Baxter opensource packages
failovermethod=priority
baseurl=http://baxter.artifactoryonline.com/baxter/opensource-yum-repos/alt/
enabled=1
gpgcheck=0
skip_if_unavailable=False
```
## ...on Debian

## ...on other platforms

Yurconf Server has a standalone distribution available. This is a tar.gz archive that contains almost everything needed to start Yurconf Server out of the box.
The bundle contains all the library needed for Yurconf Server and the wrapper scripts to start application on unix-based or windows platform.

- you download it from http://baxter.artifactoryonline.com/baxter/stable-plain-repos
- then you extract the files into directory of your choice (let's call it YURCONF_HOME)
- then you put required processors into YURCONF_HOME/lib/processor
- and finally you launch server from YURCONF_HOME/bin directory

## ...into a WebContainer

# Installing Configuration Processors

## Processor RPMs

The installation process should be strightforward if you use the linux package manager. So, you just set up YUM to use the repositories that provide necessary processors packages or you have the RPMs locally.

We recommend installing the RPMs with help of YUM, which ensures the dependencies and consistence.

Just run the `yum install <processorPackageName>` and you should be done. 

## Standalone installation

If you have installed Yurconf Server from tar.gz, then you just need to drop processor JAR files into the `YURCONF_HOME/lib/processors` directory.

## General notes

You better restart Yurconf server once processor packages are added, changed or removed.
We will review the hot-deployment possibility in some future releases.

# Installing Yurconf Client

The procedure is very similar to installing the Yurconf Server. You specify the appropriate YUM repositories and issue the command:
```
sudo yum install yurconf-client
```
This will install Yurconf Client JARs into the directories:
- `/usr/share/java/yurconf` for a standard layout
- `INSTALL_ROOT/lib` if you choose alternative layout