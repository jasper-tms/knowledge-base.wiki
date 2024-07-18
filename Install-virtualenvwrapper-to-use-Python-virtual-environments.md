Python is mostly wonderful, but the lack of a built-in environment manager is one of its biggest weaknesses. While a few environment managers exist, new users can struggle to install them because the installation instructions are sometimes not very clear. Here's my version of installation instructions for `virtualenvwrapper`, my preferred environment manager.

### Prerequisites
- Know the basics of using a terminal (bash or zsh)
- Have some version of python installed
- [Optional] Have `curl` installed

If any of these aren't true for you, go make them true before starting

### Figure out what python versions you have
Open a terminal and type `python` but don't press enter – instead press tab twice to ask the autocompleter to list all the possible completions of `python`, which will list all your python executables. You will hopefully see something like `python3` as well as perhaps something like `python3.10` or so. For each python variant that was listed when you pressed tab twice, you should run `pythonXX --version` (replacing `XX` with whatever pythons were listed in the previous step) to see exactly what version each of those pythons is. If you only have a python2.7 and no version of python3, you should install a python3 from https://www.python.org/downloads/. Consider getting a version that was released around 2 years ago to ensure it's well tested. e.g. if it's 2024, probably install python3.11 which was released in 2022.

From running the `--version` commands above, note down the most recent version of python3 you have. Then find out exactly where that python file is on your computer by running `which pythonXX` (for whichever python was the latest version), and note down the full filename of your latest python version – it will probably be something like `/usr/bin/python3/` or `/opt/homebrew/bin/python3`. We'll use this in the next step.

### Install a local (user-specific) copy of pip
Run this command: `curl -o get-pip.py https://bootstrap.pypa.io/get-pip.py`  
Example output of this command:
```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 2544k  100 2544k    0     0  1773k      0  0:00:01  0:00:01 --:--:-- 1773k
```

Next we will run the `get-pip.py` script to install pip. One key thing (which doesn't seem to really be mentioned in most install guides) is you want to be absolutely sure you know which version of python you use to run `get-pip.py`, because the pip that's installed will install packages for that specific version of python. e.g. [the official install instructions from pip](https://pip.pypa.io/en/stable/installation/) say to run `python get-pip.py`, but that's crazy because then you might not be totally sure which version of python you just used. So don't do that – run a command like one below where you very explicitly specify which version of python to use, being sure to use the full path to the latest version of python you have installed (identified in the step above):

Run this command: `/usr/bin/python3.10 get-pip.py --user`  
Example output of this command:
```
Collecting pip
  Obtaining dependency information for pip from https://files.pythonhosted.org/packages/50/c2/e06851e8cc28dcad7c155f4753da8833ac06a5c704c109313b8d5a62968a/pip-23.2.1-py3-none-any.whl.metadata
  Downloading pip-23.2.1-py3-none-any.whl.metadata (4.2 kB)
Collecting wheel
  Obtaining dependency information for wheel from https://files.pythonhosted.org/packages/b8/8b/31273bf66016be6ad22bb7345c37ff350276cfd46e389a0c2ac5da9d9073/wheel-0.41.2-py3-none-any.whl.metadata
  Downloading wheel-0.41.2-py3-none-any.whl.metadata (2.2 kB)
Downloading pip-23.2.1-py3-none-any.whl (2.1 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.1/2.1 MB 7.4 MB/s eta 0:00:00
Downloading wheel-0.41.2-py3-none-any.whl (64 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 64.8/64.8 kB 3.3 MB/s eta 0:00:00
Installing collected packages: wheel, pip
  WARNING: The script wheel is installed in '/home/phelps/.local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  WARNING: The scripts pip, pip3 and pip3.10 are installed in '/home/phelps/.local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed pip-23.2.1 wheel-0.41.2
```
In the output on your terminal, you **must** look at the `WARNING: The scripts pip, pip3 and pip3.10 are installed in...` line and see what folder pip was installed to. It can be `~/.local/bin` (typical on Linux) or `~/Library/Python/X.X/bin` (on some Macs) or perhaps something else. That directory needs to be added to your `PATH`. Add that folder to your path by adding this sort of line to your shell startup script (`~/.bashrc`):

    export PATH=$HOME/.local/bin:$PATH

Replacing the path with whatever the `WARNING:` in the previous command told you about where pip is installed.

If you're not used to using a text editor like vim, you could add the line above to your shell startup file this terminal command:

    echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc

(replace `~/.bashrc` with `~/.zshrc` if you're on a Mac and using Z shell instead of bash.) After adding this line, restart your terminal. The command `which pip` should now print out `/home/{you}/.local/bin/pip` or equivalent if your pip is in a different location.

### Install a local (user-specific) copy of virtualenvwrapper
Run this command: `pip install --user virtualenvwrapper`  
Example output of this command:
```
Collecting virtualenvwrapper
  Downloading virtualenvwrapper-4.8.4.tar.gz (334 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 334.9/334.9 kB 1.1 MB/s eta 0:00:00
  Preparing metadata (setup.py) ... done
Collecting stevedore (from virtualenvwrapper)
  Obtaining dependency information for stevedore from https://files.pythonhosted.org/packages/4b/68/e739fd061b0aba464bef8e8be48428b2aabbfb3f2f8f2f8ca257363ee6b2/stevedore-5.1.0-py3-none-any.whl.metadata
  Downloading stevedore-5.1.0-py3-none-any.whl.metadata (2.2 kB)
Collecting virtualenv (from virtualenvwrapper)
  Obtaining dependency information for virtualenv from https://files.pythonhosted.org/packages/4e/8b/f0d3a468c0186c603217a6656ea4f49259630e8ed99558501d92f6ff7dc3/virtualenv-20.24.5-py3-none-any.whl.metadata
  Downloading virtualenv-20.24.5-py3-none-any.whl.metadata (4.5 kB)
Collecting virtualenv-clone (from virtualenvwrapper)
  Downloading virtualenv_clone-0.5.7-py3-none-any.whl (6.6 kB)
Collecting pbr!=2.1.0,>=2.0.0 (from stevedore->virtualenvwrapper)
  Using cached pbr-5.11.1-py2.py3-none-any.whl (112 kB)
Collecting distlib<1,>=0.3.7 (from virtualenv->virtualenvwrapper)
  Obtaining dependency information for distlib<1,>=0.3.7 from https://files.pythonhosted.org/packages/43/a0/9ba967fdbd55293bacfc1507f58e316f740a3b231fc00e3d86dc39bc185a/distlib-0.3.7-py2.py3-none-any.whl.metadata
  Downloading distlib-0.3.7-py2.py3-none-any.whl.metadata (5.1 kB)
Collecting filelock<4,>=3.12.2 (from virtualenv->virtualenvwrapper)
  Obtaining dependency information for filelock<4,>=3.12.2 from https://files.pythonhosted.org/packages/5e/5d/97afbafd9d584ff1b45fcb354a479a3609bd97f912f8f1f6c563cb1fae21/filelock-3.12.4-py3-none-any.whl.metadata
  Downloading filelock-3.12.4-py3-none-any.whl.metadata (2.8 kB)
Collecting platformdirs<4,>=3.9.1 (from virtualenv->virtualenvwrapper)
  Obtaining dependency information for platformdirs<4,>=3.9.1 from https://files.pythonhosted.org/packages/14/51/fe5a0d6ea589f0d4a1b97824fb518962ad48b27cd346dcdfa2405187997a/platformdirs-3.10.0-py3-none-any.whl.metadata
  Downloading platformdirs-3.10.0-py3-none-any.whl.metadata (11 kB)
Downloading stevedore-5.1.0-py3-none-any.whl (49 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 49.6/49.6 kB 704.5 kB/s eta 0:00:00
Downloading virtualenv-20.24.5-py3-none-any.whl (3.7 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 3.7/3.7 MB 441.3 kB/s eta 0:00:00
Downloading distlib-0.3.7-py2.py3-none-any.whl (468 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 468.9/468.9 kB 412.9 kB/s eta 0:00:00
Downloading filelock-3.12.4-py3-none-any.whl (11 kB)
Downloading platformdirs-3.10.0-py3-none-any.whl (17 kB)
Building wheels for collected packages: virtualenvwrapper
  Building wheel for virtualenvwrapper (setup.py) ... done
  Created wheel for virtualenvwrapper: filename=virtualenvwrapper-4.8.4-py2.py3-none-any.whl size=24854 sha256=306063a4c8e53b4df68c3ae906b614564c543406313f069973ee25f565aa7859
  Stored in directory: /home/phelps/.cache/pip/wheels/71/af/d6/83c030f38429d926ccee5b857bf27a0b33df0115997053a90a
Successfully built virtualenvwrapper
Installing collected packages: distlib, virtualenv-clone, platformdirs, pbr, filelock, virtualenv, stevedore, virtualenvwrapper
Successfully installed distlib-0.3.7 filelock-3.12.4 pbr-5.11.1 platformdirs-3.10.0 stevedore-5.1.0 virtualenv-20.24.5 virtualenv-clone-0.5.7 virtualenvwrapper-4.8.4
```
Great, you now have virtualenvwrapper installed at `~/.local/bin/virtualenvwrapper.sh`

### Configure virtualenvwrapper
We'll follow the [install instructions](https://virtualenvwrapper.readthedocs.io/en/latest/install.html) but with some modifications / additional attention to a few details. Add these lines to your shell startup file (`~/.bashrc`):
```
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3.10 
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
source $HOME/.local/bin/virtualenvwrapper.sh
```
- As you can see, in the first line we're being explicit about which version of python we used to install virtualenvwrapper, which was whatever version of python we used to get pip. So change that line if necessary to match the version of python you used to install pip.
- Also notice that in the last line we source `virtualenvwrapper.sh` from `~/.local/bin` because we installed it locally.

Now restart your terminal. If this is the first time you've used virtualenvwrapper on your computer and if everything worked, you'll see this at the top of the terminal you just opened:
```
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/premkproject
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/postmkproject
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/initialize
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/premkvirtualenv
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/postmkvirtualenv
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/prermvirtualenv
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/postrmvirtualenv
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/predeactivate
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/postdeactivate
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/preactivate
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/postactivate
virtualenvwrapper.user_scripts creating /home/phelps/.virtualenvs/get_env_details
```
If that happened, great, you're done! Now you can `mkvirtualenv base` to make a "base" virtualenvironment where you install a bunch of default day-to-day use libraries that aren't specific to any particular project or complicated library you're trying to use. When you want to make an environment for some specific project, do so with `mkvirtualenv {my-project}`.