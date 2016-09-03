# Installation for Mac OSX

As I unfortunately do not own a mac for testing, this is some guidelines which might help you get some dependencies. In case the installation instructions do not work, here are some dependencies specific to Mac OSX which are required.

## Python prerequisite

+ While some versions come with their own python, it seems [discouraged to use it](https://github.com/MacPython/wiki/wiki/Which-Python) and people suggest to use another distribution. For example, [Anaconda](https://www.continuum.io/downloads#_macosx) will get you an easy way to install it.

+ You will also need a compiler (which might be already the case). If not, people suggest getting [XCode](https://developer.apple.com/xcode/download/) from the app store.

+ You will also need the GNU Scientific Library (GSL). The easiest way would be to install it using [Macports](https://www.macports.org/install.php) or [Homebrew](http://brew.sh/). After installing either one of them, simply run

~~~bash
brew install gsl
~~~  

or

~~~bash
port install gsl
~~~  

## Installing nlsam

Get a [release archive](https://github.com/samuelstjean/nlsam/releases) and run at the root of the folder.

```shell
pip install -r requirements.txt --user --process-dependency-links
python setup.py install --user
```

Now you can run the main script from your terminal.

You may also build the extension (e.g. you prefer a local git clone instead of installing stuff) and add the library to your $PYTHONPATH.

```shell
python setup.py build_ext --inplace
```