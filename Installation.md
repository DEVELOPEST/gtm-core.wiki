# Linux - Debian
GTM debian package can be downloaded from [here](https://github.com/kilpkonn/gtm-enhanced/releases) _(Releases)_   
_Download gtm .deb package_    
Install debian package as alwayas _(GUI double click or `apt install [filename]` should both work)_  
_You might have to install`ssh2` with `apt install libssh2-1-dev` manually if not installed yet (Will fix in future)_

# Linux - Generic

#### Download GTM executable
GTM executable can be downloaded from [here](https://github.com/kilpkonn/gtm-enhanced/releases) _(Releases)_   
_Download gtm-linux_  

#### Extract GTM
Extract downloaded zip to `/usr/local/bin/`  
Add run permissions `chmod +x /usr/local/bin/gtm`

# Windows - Installer

#### Download GTM installer
GTM installer can be downloaded from [here](https://github.com/kilpkonn/gtm-enhanced/releases) _(Releases)_  
_Download gtm .msi installer_  
Run installer  
_Enjoy!_

# Windows - Manual

#### Download GTM executable
GTM executable can be downloaded from [here](https://github.com/kilpkonn/gtm-enhanced/releases) _(Releases)_  
_Download gtm-windows_

#### Extract GTM
Extract downloaded zip to temporary location.  
Copy `gtm.exe` to `C:\Program Files\gtm\` _You need to create gtm directory_  
Copy `git2.ddl` to `C:\Windows\System32`  
**Note that both of the steps require Administrative privileges**

#### Add GTM to PATH
Open the Start Search, type in `env`, and choose `Edit the system environment variables`  
Click the `Environment Variables…` button.  
Under the `System Variables` section (the lower half), find the row with `Path` in the first column, and click edit.  
The `Edit environment variable` UI will appear. Here, you can click `New` and paste in `C:\Program Files\gtm`.  
Dismiss all of the dialogs by choosing `OK`. Your changes are saved! _(You might have to restart programs)_  

# macOS

#### Download GTM executable
GTM executable can be downloaded from [here](https://github.com/kilpkonn/gtm-enhanced/releases) _(Releases)_  
_Download gtm-macOS_

#### Extract GTM
Extract downloaded zip to `/usr/local/bin/`  
Add run permissions `chmod +x /usr/local/bin/gtm`