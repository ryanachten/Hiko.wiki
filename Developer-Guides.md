## Installing WordPress Locally
Installing a local server and WordPress exceeds the purpose of this documentation.
* If you’re an OS X user, we recommend reading the _[Installing WordPress Locally on Your Mac With MAMP](https://codex.wordpress.org/Installing_WordPress_Locally_on_Your_Mac_With_MAMP)_ tutorial by WordPress.org. 
* If you’re a Windows user, you may want to look for equivalent documentation using WAMP (such as this [tutorial](https://premium.wpmudev.org/blog/how-to-set-up-wordpress-locally-for-pcwindows-with-wamp/)), or XAMPP (such as this [tutorial](http://www.wpbeginner.com/wp-tutorials/how-to-create-a-local-wordpress-site-using-xampp/)). XAMPP can be run on OS X, Windows or Linux.

***

## Installing Hiko Locally
Assuming you have now got a fresh installation of the latest version of WordPress and a local SQL database to work with, we can get on with installing Hiko. Once logged in, you should be able to see the default WordPress theme activated

Depending on whether you’re looking to contribute back to Hiko, or if you’re simply wanting to test it out, there are two ways we might add Hiko into the WordPress installation:

![Default WordPress screen](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_DefaultWpScreen.png)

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
`rm -fr wp-content/`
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

***

## Activating Hiko Theme
* Login to the admin view and hover over the Appearance tab on the sidebar menu, clicking on the Themes link
![Themes page link](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_ThemeLink.png)
* You will then be redirected to the Themes page - here you should be able to see the Hiko theme available. Hover over the thumbnail and press Activate
![Theme page](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_ThemePage.png)

***

## Setting Up Plugins
Hiko is reliant on a number of plugins with specific settings to work properly. In this section, we will go through each of the plugins at the admin Plugins page and activate them with the necessary settings. First, hover over the Plugins tab on the admin sidebar menu and click Installed Plugins:\
![Installed plugins link](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_PluginsInstalledPluginsLink.png)
	
### Activate Plugins
![Activate plugin link](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_PluginsActivateLink.png)
Activate the following plugins by clicking the Activate link:
* Advanced Custom Fields
* Co-Authors Plus
* Duplicator
* Edit Flow
* JP Markdown	
* Require Featured Image
* WordPress Importer

***

## Importing Settings
* The Wordpress file contains a lot of things to make the installation process a lot quicker, including Hiko pages, sample posts and field settings. To import these, first hover over Tools tab and click the Import link
![Import setting link](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_ImporterLink.png)
* Locate the Wordpress importer and press Run Importer
![Run importer link](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_ImportRunImporter.png)
* On the import page, press Choose File and select the hiko.wordpress.xml file which came with the .zip file you downloaded from Github (or cloned, depending on your manner of installation).
![Import setting screen](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_ImportPage.png)
   * Press Upload file and import

***

## Configure Settings
![Settings link](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_SettingsLink.png)\
The following settings marked with * are required. All other settings are recommended for our implementation of Hiko (deviating may disrupt theme appearance).

### General
* _Title_ - set to title of your site (i.e. Hiko)
* _Tagline_ - set to the subtitle of site (i.e. Digital Publishing Platform)
* _* New User Default Role_ - Author

### Reading
* _* Your homepage displays_ - A static page (select below)
   * _Homepage_ - Home
   * _Posts page_ - Blog

### Discussion
* _Default article settings_ - deselect all

### Permalinks
* _Common Settings_ - Post name

### Require Featured Image
* _* Post Types that require featured images_ - Posts, Projects, Series
* _* Minimum size of the featured images_
   * _Width_ - 1000px
   * _Height_ - 500px

***

## Configure Edit Flow
* Locate the Edit Flow tab on the sidebar menu and click the Edit Flow link
![Edit Flow link](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_EditFlowLink.png)
* Disable all features except Editorial Comments and User Groups
![Disable Edit Flow features](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_EditFlowPage.png)
* On Editorial Comments sections, click Choose Post Types. Enable comments for Posts, Projects and Series. Disable comments for Pages. Click Save Changes once you’re done.
![Edit Flow comment settings](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_EditFlowCommentsSettings.png)

***

## Setting Up Menus
A final aspect of setting up Hiko is assigning pages to the top and footer navigation menus. Hover over the Appearance tab on the sidebar menu and click on the Menus link.
![Menu settings link](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_MenusLink.png)
* Be sure to activate Projects and Series in Screen Options at the top of the screen
![Menu options](https://github.com/ryanachten/Hiko/blob/master/wp-content/themes/hiko/assets/images/wiki/DeveloperDoc/Hiko_Tut_MenusOptions.png)

### Main Menu
Main Menu requires the following pages:
* _Blog_ (under the Pages dropdown)
* _Projects_ (under the _Projects -> View All_ dropdown)
* _Series_ (under the _Series -> View All_ dropdown)

* _Display location_ should be set to _The Main Menu_

### Footer Menu
Footer Menu requires the following pages:
* _Help_ (under the _Pages_ dropdown)
* _Terms_ (under the _Pages_ dropdown)
* _About_ (under the _Pages_ dropdown)
* _Contact_ (under the _Pages_ dropdown)

* _Display location_ should be set to Footer Links

***

## Editing Hiko Styles
Hiko uses SCSS styles to aid maintainability, compiled to minified CSS for performance.

First, make sure that SCSS is installed on your machine (check out the [Sass-lang](https://sass-lang.com/install) guide if you are unsure if SCSS/Sass is installed or are unsure how to install it)

### Watching for style changes
* The **input file** is located at:
`*WordPress installation root*/wp-content/themes/hiko/assets/ss/style.scss`
* The **output file** is located at:
`*WordPress installation root*/wp-content/themes/hiko/assets/css/style.css`

* To watch for changes and compile to minified css when changes are detected, we use the following scss command:
`sass --watch /*WordPress installation root*/wp-content/themes/hiko/assets/ss/style.scss:/*WordPress installation root*/wp-content/themes/hiko/assets/css/style.css --style compressed`

### Key files
* The Hiko base file which contains all of the scss partial imports is called `_hiko.scss` located at `*WordPress installation root*/wp-content/themes/hiko/assets/scss/_hiko.scss`
   * This is imported into the input scss file (`style.scss`), merged with Foundation and JointsWP styles.
* Scss partials are structured per page and component for maintainability. These are located in the same directory as the base file: 
`*WordPress installation root*/wp-content/themes/hiko/assets/scss/partials`