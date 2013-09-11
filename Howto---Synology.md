# COPS on Synology
This Howto describes how COPS can be installed on a Synology NAS box. This installation was made on a bootstrapped DS212+ with telnet access. But the bootstrapping and telnet access in itself should not be necessary to get a successful COPS install. This Howto is not describing howto gain telnet access of howto bootstrap your Synology. There are other Wiki's and forums for that.

The howto is based on several posts made at the [Mobileread forum](http://www.mobileread.com/forums/showthread.php?t=170903) and personal experiences. Credits to all people who helped putting this howto together (doncaruana, warfab, Northguy).

# Synology package

A package is available though http://www.synocommunity.com/.

You can install the package repository by following this how to http://www.synocommunity.com/faq or by downloading the package here : http://www.synocommunity.com/packages.

You may have to change your open_base_dir parameter like it's explained afterwards.

# Common steps
**1) On Synology, enable Web Station**

Control Panel -> Web Services -> Web Applications Tab: "Enable Web Station". 
Checked the following boxes: "Enable PHP Cache" and "Enable PHP safe mode..."

**2) Create a Calibre folder in the webroot.**

You will now have a share on your diskstation called "Web". Determine if you are going to put your library in the root or use a subfolder (I used a subfolder named "Calibre" - we'll run with that for now, but don't create it yet). You should probably now map this new share to a drive on your PC.

**3) Take the COPS zip file and unzip it right in your Calibre directory on the webroot share _(<webroot>/Calibre)_.**

**4) Make a new copy of the file called _"config_default.php"_ and name it _"config_local.php"_**
# If you want your Calibre directory inside your webroot
**5) Add the calibre database from your PC to the webroot folder.**

I prefer a subfolder, so I installed the database in _<webroot>/Calibre/Data/_. The database can be found by examining the library location from within Calibre. You can click on the icon on the menu bar at the top of calibre (that looks like the calibre "logo") and it will say "Your calibre library is currently located at ...". For Win7, this is C:\Users\<your user name>\Calibre Library.

You should copy the file _metadata.db_ and all subfolders.

**6) Edit the file _"config_local.php"_** 

You must change the reference to the data location:

`$config['calibre_directory'] = './Data/';`

`$config['calibre_internal_directory'] = './Data/';`

Optionally, if you'd like and change the name of the library and the timezone.

The library name is here:
`$config['cops_title_default'] = "Sebastien's COPS";`

The timezone is here:
`$config['default_timezone'] = "Europe/Paris";`

**7) Test Calibre**

Go back into it and click on that same icon as above and select "Switch/create library". Put the path to your new location (Use the mapped drive, but a UNC path might work too - \\diskstation\web\Calibre\Data). Make sure and click "Use the previously existing library at the new location". At this point you should have your calibre library working on your diskstation. You can leave calibre pointed to the new library location and use it there.

**8) Test COPS**

Now you just need to get your reader of choice to recognize the OPDS catalog. Point the web browser of your reader to the IP address and Calibre folder (for instance 192.168.1.10/Calibre/) of your NAS and start browsing your catalog. NB: do not reference the Data folder directly.
# If you want your Calibre directory outside your webroot

**5') Change your open_base_dir**

I choose to install in a shared folder named "logiciel" and the full path is :

/volume1/logiciel/feedbook

I had to go to Control Panel -> Web Services -> Web Applications and Customise PHP open_base_dir to append :

`:/volume1/logiciel/feedbook/`

You'll have to load your Calibre database to your shared folder

**6) Edit the file _"config_local.php"_** 

`$config['calibre_directory'] = '/volume1/logiciel/feedbook/';`

`$config['calibre_internal_directory'] = '/volume1/logiciel/feedbook/';`

`$config['cops_x_accel_redirect'] = "X-Sendfile";`

If you use at least DSM 4.1 you can also enable URL rewriting : 

`$config['cops_use_url_rewriting'] = "1";`