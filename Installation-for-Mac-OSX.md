# Installation for Mac OSX

As I unfortunately do not own a mac for testing, here are some guidelines which might help you get started.

## Python prerequisite

+ While some versions come with their own python, it seems [discouraged to use it](https://github.com/MacPython/wiki/wiki/Which-Python) and people suggest to use another distribution. For example, [Anaconda](https://www.continuum.io/downloads#_macosx) will get you an easy way to install it.

+ You will also need a compiler (which might already be installed). If not, people suggest getting [XCode](https://developer.apple.com/xcode/download/) from the app store. Installing homebrew will also install the command line version of XCode at the same time, so you might just skip directly to the next step as it seems ot be sufficient.

## Installing the GNU Scientific Library (GSL)

+ The easiest way is to install it using [Homebrew](http://brew.sh/) by running

~~~bash
brew install gsl
~~~  

## Installing nlsam

Get a [release archive](https://github.com/samuelstjean/nlsam/releases) and run at the root of the folder.

```shell
pip install -r requirements.txt --user --process-dependency-links
python setup.py install --user
```

This will download and build the various dependencies you might not already have installed. 

## Spams and openmp support

Do note though that for convenience, this will build a version of spams for which I have deactivated openmp support on Mac OSX only for simplicity of compiling. You can also grab some [wheel files](https://github.com/samuelstjean/spams-python/releases/tag/0.1) instead of compiling spams if you prefer.

So, if you would like to use spams in another project which might take advantage of its openmp multi-threading capability (nlsam is using python multiprocessing, so it does not cause any performance hit in our case), be sure to install the [original version](http://spams-devel.gforge.inria.fr/downloads.html) along with an openmp enabled compiler.

## Running nlsam

Now you can run the main nlsam_denoising script from your terminal, see the [example](https://github.com/samuelstjean/nlsam/tree/master/example) for guidelines.

You may also build the extension (e.g. you prefer a local git clone instead of installing stuff) and add the library to your $PYTHONPATH.

```shell
python setup.py build_ext --inplace
```