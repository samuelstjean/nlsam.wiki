# Unofficial support for spams with python 3

While most module in NLSAM works for both python 2 and python 3, spams does not have an official release (yet) supporting python 3. For those interested, I have patched the original package with the files from the [Arch user repository](https://aur.archlinux.org/packages/python-spams-svn/) and built some wheels file, which are available over [here](https://github.com/samuelstjean/spams-python/releases). 

This version works both for python 2 and python 3 and is the one fetched by the setup.py and requirements.txt if you do not have spams already installed.

You can build and install it with

~~~bash
pip install https://github.com/samuelstjean/spams-python/releases/download/0.1/spams-python-v2.5-python3.zip --user
~~~