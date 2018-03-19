**This guide assumes you are following it continuously and does not repeat things like activating the virtualenvironment. If you stop following this guide half way through you may need to do so again.**

1. Setup your account with reclaim hosting (https://reclaimhosting.com/)
2. Login to your Reclaim account over SSH
3. Clone Janeway using the command `git clone https://github.com/BirkbeckCTP/janeway.git`
![](https://www.openlibhums.org/hosted_files/wiki/terminal.png)
4. Login to your Reclaim Cpanel and select `Setup Python App`
![](https://www.openlibhums.org/hosted_files/wiki/python.png)
5. Create a new python app using python version 3.5 similar to below (note: I cloned janeway into a folder called jw, if you cloned it directly it would be `janeway/src`):
![](https://www.openlibhums.org/hosted_files/wiki/python2.png)
6. After you have saved your new python app, edit the WSGI file location so it looks like `/home/janewayuser/jw/src/core/wsgi.py` then press restart. 
![](https://www.openlibhums.org/hosted_files/wiki/wsgi.png)
7. Copy the "command for entering virtual environment" and paste this into your terminal to activate virtualenv. If this command has worked you will see (jw/src:3.6) or similar before your username in the terminal like below:
![](https://www.openlibhums.org/hosted_files/wiki/source.png)
8. Move into the janeway folder `cd jw/`
9. Next we need to install requirements, we run `pip3 install -r requirements.txt` 
![](https://www.openlibhums.org/hosted_files/wiki/pip.png)
10. Now we need to create a MySQL database for Janeway to use. Reclaim has an interface for this, create a new database (remember the name you use) and then create and add a privileged user.
![](https://www.openlibhums.org/hosted_files/wiki/sql1.png)
![](https://www.openlibhums.org/hosted_files/wiki/sql2.png)
![](https://www.openlibhums.org/hosted_files/wiki/sql3.png)
11. Move into the src folder `cd src/`
12. Copy exmample_settings to settings `cp core/example_settings.py core/settings.py`
![](https://www.openlibhums.org/hosted_files/wiki/settings.png)
13. Edit the settings file and update the database credentials using the user and database you created above:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'martindev_jw',
        'USER': 'martindev_jw',
        'PASSWORD': 'the+password_you-created',
        'HOST': 'localhost',
        'PORT': '3306',
        'OPTIONS': {'init_command': 'SET default_storage_engine=INNODB'},
    }
}
```
14. You should also set `DEFAULT_HOST = 'https://www.example.org'` to whatever the base host you used in the Python App setup was, for us that was `anoterdemo.janeway.systems` so `DEFAULT_HOST = 'https://anotherdemo.janeway.systems'`
15. Open PHPMyAdmin from the cpanel menu, select the database you created and press the Operations button in the menu. Update the collation to `utf8_general_ci`
![](https://www.openlibhums.org/hosted_files/wiki/utf.png)
16. From inside `jw/src/` run `python3 manage.py install_janeway` to begin the installation process.
17. We now need to add symbolic links for the static assets, you will need to move into the root directory of the subdomain you are using, this can be found on the Subdomains page. The command looks like: `ln -s ~/jw/src/collected-static/ static`
18. Open the install page as requested at the end of the install process.
19. You should deploy Lets Encrypt certs for your subdomains to ensure they are secure.