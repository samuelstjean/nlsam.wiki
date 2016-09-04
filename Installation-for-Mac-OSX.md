# Installation for Mac OSX

As I unfortunately do not own a mac for testing, this is some guidelines which might help you get some dependencies. In case the installation instructions do not work, here are some dependencies specific to Mac OSX which are required.

## Python prerequisite

+ While some versions come with their own python, it seems [discouraged to use it](https://github.com/MacPython/wiki/wiki/Which-Python) and people suggest to use another distribution. For example, [Anaconda](https://www.continuum.io/downloads#_macosx) will get you an easy way to install it.

+ You will also need a compiler (which might already be installed). If not, people suggest getting [XCode](https://developer.apple.com/xcode/download/) from the app store. Installing homebrew will also install the command line version of XCode at the same time, so you might just skip directly to the next step as it seems ot be sufficient.

## Installing the GNU Scientific Library (GSL)

+ The easiest way is to install it using [Homebrew](http://brew.sh/) by running

~~~bash
brew install gsl
~~~  

## Installing spams

You will also need to grab a build of spams (which is automatically downloaded when building nlsam). As it uses openmp, you will thus need an openmp compliant build of gcc, which can be installed with

~~~bash
brew reinstall gcc --without-multilib
~~~ 

Compiling with homebrew takes around 1 hour, but you could also remove the -fopenmp compile option from the spams setup.py at line 13 and line 19 to just build it without multi-threading support (though I do not recommend that if you can avoid it for speed consideration as compiling gcc is a one time process only).

## Installing nlsam

Get a [release archive](https://github.com/samuelstjean/nlsam/releases) and run at the root of the folder.

```shell
pip install -r requirements.txt --user --process-dependency-links
python setup.py install --user
```

Now you can run the main nlsam_denoising script from your terminal, see the [example](https://github.com/samuelstjean/nlsam/tree/master/example) for guidelines.

You may also build the extension (e.g. you prefer a local git clone instead of installing stuff) and add the library to your $PYTHONPATH.

```shell
python setup.py build_ext --inplace
```