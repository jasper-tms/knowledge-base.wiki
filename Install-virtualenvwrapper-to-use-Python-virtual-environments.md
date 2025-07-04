### Motivation
Python's greatest strength is the large ecosystem of powerful packages that can be easily downloaded and used, allowing you to leverage the entire world's efforts to solve problems without having to solve them yourself. However, different packages can fight about what versions of other packages they want installed – a common experience is that one package might require that you have numpy version 2 installed where another package might require that you have numpy version 1 installed, and you can't have both installed at the same time. How do we handle this? We have to install these packages in different environments, which are basically boxes in which to install a collection of packages in a way that are completely isolated from what's happening in other boxes. Knowing how to make an environment for each different project you're working on so that each one can have its own collection of python packages is a fundamental Python skill.

A few environment managers exist:
- Python's built-in module `venv`
- The Python Packaging Authority's module `virtualenv`, a more powerful version of `venv`
- The community-developed `virtualenvwrapper`, which is just `virtualenv` plus some additional terminal commands improve quality of life
- Anaconda's `conda`, which manages environments not just for python code but for software more generally

Installing and using an environment manager is a critical for success in Python, but unfortunately the installation instructions for some of these environment managers are not very clear, making it hard for new users to get started. Here's my attempt at making clear installation instructions for `virtualenvwrapper`, my preferred environment manager.

### Prerequisites
- Know the basics of using a terminal (bash or zsh)
- Have some version of python installed ([downloads page](https://www.python.org/downloads/))

If either of these aren't true for you, go make them true before continuing.

### Figure out what python versions you have
Open a terminal and type `python` but don't press enter – instead press tab twice to ask the autocompleter to list all the possible completions of `python`, which will list all your python executables. You will hopefully see something like `python3` as well as perhaps something like `python3.10` or so. For each python variant that was listed when you pressed tab twice, you should run `pythonXX --version` (replacing `XX` with whatever pythons were listed in the previous step) to see exactly what version each of those pythons is. If you only have a python2.7 and no version of python3, you should install a python3 from https://www.python.org/downloads/. Consider getting a version that was released around 2 years ago to ensure it's well tested. e.g. if it's 2024, probably install python3.11 which was released in 2022.

From running the `--version` commands above, note down the most recent version of python3 you have. Then find out exactly where that python file is on your computer by running `which python3.12` (for whichever python was the latest version), and note down the full filename of your latest python version – it will probably be something like `/usr/bin/python3.12` or `/opt/homebrew/bin/python3.12`. We'll use this in the next step.

### Make a venv
Python usually comes with a simple way to make virtual environments, the [venv module](https://docs.python.org/3/library/venv.html). (If you're on Linux, you may need to run `sudo apt install python3.XX-venv` to install it, replacing `xx` with whatever your latest version of python is.) You _can_ directly learn how to use `venv` and use it for virtual environment management, but we want to install the more convenient tools that are part of the `virtualenvwrapper` module. In what feels like building a Russian nesting doll, we will actually start by making an enviornment with `venv`, then inside that `venv`-managed environment we will install `virtualenvwrapper`, which will then allow us to make new `virtualenvwrapper`-managed environments (the final goal).

In your terminal run the following commands, replacing `/usr/bin/python3.12` on the last command with the full path to whatever the latest version of python you have on your computer is (which you determined from the step above):

    cd ~
    mkdir .venv
    cd .venv
    /usr/bin/python3.12 -m venv venv-for-virtualenvwrapper
    source venv-for-virtualenvwrapper/bin/activate

After this completes, the env name should be prepended to your terminal prompt, so you should see something like `(venv-for-virtualenvwrapper) user@computer:~/.venv`. Confirm that everything is good to go by running the command `which pip` and checking that the terminal prints `~/.venv/venv-for-virtualenvwrapper/bin/pip`. If so, move on to the next step. If something went wrong, as your favorite LLM for help.


### Install virtualenvwrapper
Copy-paste these commands into your terminal

    source ~/.venv/venv-for-virtualenvwrapper/bin/activate
    pip_path=$(which pip)
    pip_found=0
    pip_path_valid=0
    if [ -n "$pip_path" ]; then pip_found=1; fi
    if [ -z "${pip_path/*venv-for-virtualenvwrapper*/}" ]; then pip_path_valid=1; fi
    if [ "$pip_found" -eq 1 -a "$pip_path_valid" -eq 1 ]; then pip install virtualenvwrapper; fi

If pip is found in the venv, then the final command above will install virtualenvwrapper, and the terminal will print out something like:
```
Collecting virtualenvwrapper
  Downloading virtualenvwrapper-6.1.1-py3-none-any.whl (22 kB)
Collecting virtualenv
  Downloading virtualenv-20.31.2-py3-none-any.whl (6.1 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 6.1/6.1 MB 53.6 MB/s eta 0:00:00
Collecting virtualenv-clone
  Using cached virtualenv_clone-0.5.7-py3-none-any.whl (6.6 kB)
Collecting stevedore
  Downloading stevedore-5.4.1-py3-none-any.whl (49 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 49.5/49.5 KB 2.9 MB/s eta 0:00:00
Collecting pbr>=2.0.0
  Downloading pbr-6.1.1-py2.py3-none-any.whl (108 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 109.0/109.0 KB 5.8 MB/s eta 0:00:00
Collecting distlib<1,>=0.3.7
  Downloading distlib-0.3.9-py2.py3-none-any.whl (468 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 469.0/469.0 KB 27.7 MB/s eta 0:00:00
Collecting platformdirs<5,>=3.9.1
  Downloading platformdirs-4.3.8-py3-none-any.whl (18 kB)
Collecting filelock<4,>=3.12.2
  Downloading filelock-3.18.0-py3-none-any.whl (16 kB)
Requirement already satisfied: setuptools in ./.venv/venv-for-virtualenvwrapper/lib/python3.10/site-packages (from pbr>=2.0.0->stevedore->virtualenvwrapper) (59.6.0)
Installing collected packages: distlib, virtualenv-clone, platformdirs, pbr, filelock, virtualenv, stevedore, virtualenvwrapper
Successfully installed distlib-0.3.9 filelock-3.18.0 pbr-6.1.1 platformdirs-4.3.8 stevedore-5.4.1 virtualenv-20.31.2 virtualenv-clone-0.5.7 virtualenvwrapper-6.1.1
```
Great, you now have virtualenvwrapper installed at `~/.venv/venv-for-virtualenvwrapper/bin/virtualenvwrapper.sh`. Let's do the last step of configuring it.

### Configure virtualenvwrapper
We'll follow the [install instructions](https://virtualenvwrapper.readthedocs.io/en/latest/install.html) but with some modifications / additional attention to a few details. Add these lines to your shell startup file (`~/.bashrc`):
```
venv_root=$HOME/.venv/venv-for-virtualenvwrapper
export VIRTUALENVWRAPPER_PYTHON=$venv_root/bin/python
export VIRTUALENVWRAPPER_VIRTUALENV=$venv_root/bin/virtualenv
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
source $venv_root/bin/virtualenvwrapper.sh
```

After saving that file, open up a new terminal tab/window. If this is the first time you've used virtualenvwrapper on your computer and if everything worked, you'll see this at the top of the terminal you just opened:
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
If that happened, great, you're done! Now should now run `mkvirtualenv base` to make a "base" environment where you install a bunch of default day-to-day use libraries that aren't specific to any particular project or complicated library you're trying to use. When you want to make an environment for some specific project, do so with `mkvirtualenv blah` with blah being whatever you want to name the environment. You can use the command `workon` to see all the virtualenvwrapper-managed environments you have, and run `workon blah` to activate a specific environment. Now you can `pip install numpy` or whatever other packages you want and they'll be installed into the active environment, nicely isolated from other environments for other projects.