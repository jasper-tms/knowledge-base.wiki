Python is mostly wonderful, but the lack of a built-in environment manager is one of its biggest weaknesses. While a few environment managers exist, new users can struggle to install them because the installation instructions are sometimes not very clear. Here's my version of installation instructions for `virtualenvwrapper`, my preferred environment manager.

### Prerequisites
- Know the basics of using a terminal (bash or zsh)
- Have some version of python installed
- [Optional] Have `curl` installed

If any of these aren't true for you, go make them true before starting

### Figure out what python versions you have
In your terminal you can type `python` and then press tab twice to ask the autocompleter to list all the possible completions of `python`, which should list all your python versions. You can also try `ls -l /usr/bin/python*` as an alternative.

### Install a local (user-specific) copy of pip
One key thing (that doesn't seem to really be mentioned in most install guides) is to be absolutely sure you know which version of python you use to run `get-pip.py`, because the pip that's installed will install packages for that specific version of python. e.g. [the official install instructions from pip](https://pip.pypa.io/en/stable/installation/) say to run `python get-pip.py`, but that's crazy because then you might not be totally sure which version of python you just used. So don't do that – run a command like one below where you very explicitly specify which version of python to use:

Run this command: `curl -o get-pip.py https://bootstrap.pypa.io/get-pip.py`  
Example output of this command:
```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 2544k  100 2544k    0     0  1773k      0  0:00:01  0:00:01 --:--:-- 1773k
```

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
As you see, you now have `pip` in `~/.local/bin`, and that directory needs to be added to your `PATH`. Do so by adding this sort of line to your shell startup script (`~/.bashrc`):

    export PATH=$HOME/.local/bin:$PATH

Then restart your terminal. The command `which pip` should now print out `/home/{you}/.local/bin/pip`.

### Install a local (user-specific) copy of virtualenvwrapper
Run `pip install --user virtualenvwrapper`


### Configure virtualenvwrapper