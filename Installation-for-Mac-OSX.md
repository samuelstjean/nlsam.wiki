# Installation for Mac OSX

As I unfortunately do not own a mac for testing, this is some guidelines which might help you get some dependencies. In case the instalation instructions do not work, here are some dependencies specific to Mac OSX which are required.

+ Fortunately, OSX El capitan (10.11) should come with it's own python 2.7 and everything. If not, [Anaconda](https://www.continuum.io/downloads#_macosx) will get you an easy way to install it.

+ You will also need a compiler (which might be already the case). If not, people suggest getting [XCode](https://developer.apple.com/xcode/download/) from the app store.

+ You will also need the GNU Scientific Library (GSL). The easiest way would be to install it using [Macports](https://www.macports.org/install.php) or [Homebrew](http://brew.sh/). After installing either one of them, simply run

~~~bash
brew install gsl
~~~  

or

~~~bash
port install gsl
~~~  
