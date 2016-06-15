# Unofficial support for spams with python 3

While most module in NLSAM works for both python 2 and python 3, spams does not have an official release (yet) supporting python 3. For those interested, I have patched the original package with the files from the [Arch user repository](https://aur.archlinux.org/packages/python-spams-svn/) and made them available over [here](https://github.com/samuelstjean/spams-python/releases). 

Simply download the zip file and install it as you would do with the official release, except this one now works with python 3. I also built wheels for python 2.7 and 3.5 on linux to save time compiling the package (pip install wheel_file.whl).