# COPS on Synology
This Howto describes how COPS can be installed on a Synology NAS box

# Synology package

A package is available though http://www.synocommunity.com/.

You can install the package repository by following this how to http://www.synocommunity.com/faq or by downloading the package here : http://www.synocommunity.com/packages.

You may have to change your open_base_dir parameter like it's explained afterwards.

> If you're using _DSM 5_ please read the [FAQ](https://github.com/seblucas/cops/wiki/FAQ).

> if you're using _DSM 6_: Install package "Web Station", the settings are there AND give the group http read access to the ebooks shared folder.

# Common steps
**1) On Synology, enable Web Station**

Control Panel -> Web Services -> Web Applications Tab: "Enable Web Station". 
Checked the following boxes: "Enable PHP Cache" and "Enable PHP safe mode..." [This option does not exist in DSM 6.0.1-7393_1]

**2) Change your open_base_dir**

I choose to install in a shared folder named "logiciel" and the full path is :

/volume1/logiciel/feedbook

I had to go to Control Panel -> Web Services -> Web Applications and Customise PHP open_base_dir to append :

`:/volume1/logiciel/feedbook/`

You'll have to load your Calibre database to your shared folder and set permission to the new 'http' group if your database is not found

**3) If needed, edit the file _"config_local.php"_** 

`$config['calibre_directory'] = '/volume1/logiciel/feedbook/';`

If you use at least DSM 4.1 you can also enable URL rewriting : 

`$config['cops_use_url_rewriting'] = "1";`

**4) Avoid default 'public' shared folder**

Note that the default 'public' shared folder cannot be used for your Calibre database. It seems to create access issues. Avoid it in order to allow COPS to work fine.