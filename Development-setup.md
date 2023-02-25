If you are here, then you want to setup Shopdeck under a quick setup!

Even if it is "quick", its actually quite long to get it working.

But once it works, it works!

## Requirements
- Charles proxy (https://charlesproxy.com)
- Git (https://git-scm.com)
- Python 3.10+ (https://getpython.com)
- SciresM's SSL Patch (.ips patch added by Internal Loss) (https://github.com/InternalLoss/3DS-SSL-Patch)
- Ideally, a Linux system (Ubuntu, Debian, Arch or others)

# Special note about the patch
To be sure the patch will work, press SELECT on boot to access Luma3DS menu.

Select "Enable loading external FIRMs and modules".

It should now work.

# Special note about Charles
If Charles, when started, starts to record your PC networking activity, go to "Proxy", "Proxy Settings", and click on the "Windows" tab.

You should see something similar to "Windows Proxy". Disable it. You should be good to go!

## Instructions

### Setup Charles
1. Download ClCert.p12 from https://github.com/InternalLoss/3DS-SSL-Patch.
2. Launch Charles. Click on "Proxy", then on "SSL Proxying Settings", then click on "Enable SSL Proxying" if not enabled by default.
3. In the same window, click on "Add" in the "Include" column. Put * in host, and * in port, like this:

![](https://media.discordapp.net/attachments/476072409330483220/1079021516001378444/image.png)

4. Click on the "Client Certificates" tab. Click on "Create secure store". Put a password of your choice (remember it).
5. Now, click on the "Add" button. Put * in host and in port like before, and your window should look like this:

![](https://media.discordapp.net/attachments/476072409330483220/1079022809998700646/image.png)

6. Press "Import P12".
7. Navigate to the place where you put "ClCert.p12", and select it, and click OK.
8. It should ask for a password. Put "3ds" as the password, and hit OK. Your window should look like this now:

![](https://media.discordapp.net/attachments/476072409330483220/1079023301701148712/image.png)

9. Press OK to finish the setup.
### Setup your 3DS
1. Be sure the SSL Patch is installed; if not, follow the instructions here: https://github.com/InternalLoss/3DS-SSL-Patch
2. Power on your 3DS and launch System Settings.
3. Go to Internet Settings.
4. Select your connection, and click Modify.
5. Go to the 2nd page, and hit "Proxy server"
6. Enable the proxy server, and click "Proxy settings"
7. Put your computer's local IP as host, and 8888 as the port.
8. Save the connection with updated settings.
9. Return to home menu.

If you see a popup appear on your PC saying that a unknown client tried to connect to Charles, hit Allow. This is your 3DS connecting.

If everything went well, you should see some requests to nintendo.net. If they succeed, then CONGRATS!, your console is now being recorded by Charles.

If you have issues, however, join this discord server and ask for help in #support: https://discord.com/invite/WHrpZvVgdK

### Setup Shopdeck
1. Open a terminal.
2. Launch the following command to clone the repository `git clone https://github.com/LetsShop3DS/shopdeck`.
3. Now, get into the repository: `cd shopdeck`
4. To install dependencies, put the following command: `python -m pip install -r requirements.txt`
5. Now, let's setup the server. Go to shopdeck/settings.py and start modifying things as your liking. BE SURE TO CHANGE THE KEY!!!!
6. Once you've done necessary modifications, type `python manage.py makemigrations` and `python manage.py makemigrations shopdeckdb` to prepare database migration.
7. Now, to migrate the database: `python manage.py migrate`.
8. Download mkcert, to generate development certificates: https://github.com/FiloSottile/mkcert/releases/
9. Open a terminal where you put mkcert.
10. Execute this command: `[mkcert file] [your computer local ip address]`
11. It should now generate 2 files: a [ip].pem file and a [ip]-key.pem file.
12. Now, move those files to the shopdeck directory.
13. Now, let's create your admin account. Create a terminal in the shopdeck directory, and execute: `python manage.py createsuperuser`.
14. Let's execute both servers now! On the same terminal, type: `python3 manage.py runserver_plus --cert-file [your pem file] --key-file [your pem key file] [your local ip address]:9000`
15. Open a new terminal in the shopdeck directory, and run: `flask --app main run --cert [your pem file] --key [your pem key file] -h [your local ip address] -p 8000`

Now both server should run!

### Configure Charles with Shopdeck
_later_