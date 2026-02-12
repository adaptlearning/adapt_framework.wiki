## Introduction

The [Adapt-CLI](adaptlearning/adapt_framework/wiki/Adapt-Command-Line-Interface) provides a command for creating a course. The command downloads and installs the latest public release of the Adapt framework. It is the easiest way for a developer/author to [set up a development environment](https://github.com/adaptlearning/adapt_framework/wiki/Setting-up-your-development-environment#installation).

There may be times when using the command line interface is unsuitable (e.g. when installing the develop branch or when installing a fork or test package). Such situations require manual installation, and the following instructions aim to help.  

## Installation Overview

1. **<a href="#1">Install prerequisites.</a>**  
Installation of the Adapt framework depends on Node, Git, Grunt, and the Adapt-CLI.

2. **<a href="#2">Get the framework.</a>**  
Use the [Adapt-CLI](adaptlearning/adapt_framework/wiki/Adapt-Command-Line-Interface) or download the source code from its repository on GitHub.

3. **<a href="#3">Install module dependencies.</a>**  
Use `npm` and `adapt` to install required packages and plug-ins.

4. **<a href="#4">Run the application.</a>**  
Build the supplied sample course and start a server.

## <a name="1"></a>1. Install Prerequisites

Install the following before proceeding:

* <a href="http://git-scm.com/downloads" target="_blank">Git</a>
* <a href="http://nodejs.org/" target="_blank">Node.js</a> (the LTS version - make sure it is an even-numbered release)
* <a href="http://gruntjs.com/" target="_blank">grunt-cli</a>
* <a href="https://github.com/adaptlearning/adapt-cli" target="_blank">adapt-cli</a>  

> **Tips:**
>
> * To verify if a requirement is already installed, [check for its version.](https://github.com/adaptlearning/adapt_authoring/wiki/Just-Enough-Command-Line-for-Installing#check-version)  
> * Windows users should run these commands in Git Bash if Git was installed using default settings.
> * Mac and Linux users may need to prefix the commands with `sudo` or give yourself elevated permissions on the /usr/local directory as documented <a href="http://foohack.com/2010/08/intro-to-npm/#what_no_sudo" target="_blank">here</a>.

## <a name="2"></a>2. Get the Framework

Using [Adapt-CLI](adaptlearning/adapt_framework/wiki/Adapt-Command-Line-Interface), you can simply run:

`adapt create course`

This will download the framework to a location of your choosing.

Alternatively, you can download the Adapt framework as a ZIP and extract the files. Open a console interface (e.g. Git Bash, Terminal on macOS, Powershell or CMD.exe) and navigate to the extracted folder (typically adapt_framework-master, but you can safely rename this).

## <a name="3"></a>3. Install Module Dependencies

With the Adapt framework folder as your current working directory, run the following command:

`npm install`  

This will install all of the package dependencies of the framework. Be patient. If any error occurs, read the output. Determine if a dependency failed to install properly, if you forgot to install one of the prerequisites, or if you require elevated permissions. If you need assistance troubleshooting, consult the [GitHub Issues](https://github.com/adaptlearning/adapt_framework/issues) for troubleshooting. If this command completes successfully, run the following command:

`adapt install`

This will download all of the Adapt plug-ins to the correct locations in the framework.

## <a name="4"></a>4. Run the Application

Build the included sample course by running the following command:

`grunt build`  

Start a server by running the following command:

`grunt server`  

To view the course, open a browser to the following URL:
[http://localhost:9001](http://localhost:9001)

Then, to terminate the server, press `ctrl+c`.
