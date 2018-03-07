## Installing WordPress Locally
Installing a local server and WordPress exceeds the purpose of this documentation.
* If you’re an OS X user, we recommend reading the _[Installing WordPress Locally on Your Mac With MAMP](https://codex.wordpress.org/Installing_WordPress_Locally_on_Your_Mac_With_MAMP)_ tutorial by WordPress.org. 
* If you’re a Windows user, you may want to look for equivalent documentation using WAMP (such as this [tutorial](https://premium.wpmudev.org/blog/how-to-set-up-wordpress-locally-for-pcwindows-with-wamp/)), or XAMPP (such as this [tutorial](http://www.wpbeginner.com/wp-tutorials/how-to-create-a-local-wordpress-site-using-xampp/)). XAMPP can be run on OS X, Windows or Linux.

***

## Installing Hiko Locally
Assuming you have now got a fresh installation of the latest version of WordPress and a local SQL database to work with, we can get on with installing Hiko. Once logged in, you should be able to see the default WordPress theme activated

Depending on whether you’re looking to contribute back to Hiko, or if you’re simply wanting to test it out, there are two ways we might add Hiko into the WordPress installation:

### General
* Download the .zip file from our [GitHub repo](https://github.com/ryanachten/Hiko) via the _Clone or download_ button
* Unzip the _Hiko-master.zip_ folder and copy the contents of the resulting folder
* Locate the folder containing your local WordPress installation
* Paste the contents of the zipped folder inside of the WordPress installation folder (WordPress root directory)
   * **Important:** When prompted if you want to _Stop, Merge or Replace_ the contents of ‘wp-content’ click _Replace_

### Development
To install Hiko via the command line, retaining the git repository information, one approach is:
* **Note:** these instructions assume both Bash and Git are installed on the development workspace

* `cd` into the WordPress installation directory (i.e. ../root/hiko)
* Remove the wp-content folder from the installation:
`rm -fr wp-content/``
* Clone the Hiko git repository into the local directory:
`git clone https://github.com/ryanachten/Hiko.git`
* Move contents out of Hiko repository into main installation folder:
   * `mv Hiko/* ./`
   * `mv Hiko/.git ./`
   * `mv Hiko/.gitignore ./`
* Check you’re up-to-date with the Hiko repository via
`git status`
   * Should return: _Your branch is up-to-date with ‘origin/master’._
* Remove unneeded Hiko folder
  `rm -fr Hiko`