Here are some non-comprehensive instructions that worked for folks in lab. Instructions can also be found at http://www.pyrosetta.org/dow.


## Instructions that worked for Chris on Mac OS and linux

First, you need to get the binaries
To download the binaries from the website
  - https://graylab.jhu.edu/download/PyRosetta4/archive/release
    - Username: pose
    - Password: [ask someone in lab]
  - Go into the folder corresponding to your OS and desired version
  - download the tar.bz2 file you want
  - unpack binaries where you want the folder to live, and rename if you want (I rename to PyRosetta)
To download from github:
  - `git clone https://login@graylab.jhu.edu/download/PyRosetta4/git/release/PyRosetta4.Release.python38.mac.release.git`
  - git releases found at http://graylab.jhu.edu/download/PyRosetta4/git/release/
  - NOTE: in order to update these repositories, use `git fetch && git reset --hard origin/master && git clean -fd`
To build binaries from Rosetta download
  - explained at http://www.pyrosetta.org/documentation#TOC-2.-Building-PyRosetta
  - I do this with Rosetta installed from github:
  - `cd ~/Rosetta/main/source/src/python/PyRosetta`
  - `python build.py -j24 --create-package ~/PyRosetta`
Now, you have the binaries, you can install
To install to the default system python, run:
  - `cd ~/PyRosetta/setup`
  - `python setup.py install`
To install into a pipenv, starting from the directory with the Pipfile:
  - `pipenv shell`
  - `pipenv install ~/PyRosetta/setup`