## MyFrame Wiki
MyFrame is optimized for Apache2. i'm looking forward to optimize it for nginx and other web server. _The commands are for Linux based systems._
### 1. Installation
#### 1.1 Download MyFrame from GitHub
Click [here](https://github.com/xolf/myframe/archive/master.zip) for downloading MyFrame on your machine. Unzip the archive in your web folder.
#### 1.2 Setup Apache
First of all you have to set ```AllowOverride None``` to ```AllowOverride All``` and install Mod rewrite with ```a2enmod rewrite```. Restart apache after installing.
### 2. Variables and Functions
#### 2.1 Variables
* ROUTE : Returns the URL e.g. http://start/new/setup, ROUTE = /start/new/setup
* $varRoute : Returns the URL seperated by "/" e.g. http://start/new/setup, ```$varRoute[0] = start, $varRoute[1] = new, $varRoute[2] = setup```

#### 2.2 Functions
* getView($view) : Returns the path to the files in thw views folder e.g. ````getView('test') = 'view/test.php'```

### 3. Reporting an Issue
If you have found a bug, or want to have a new function in MyFrame, I'll be happy when you post it on the [MyFrame Issue](https://github.com/xolf/myframe/archive/master.zip) page.

