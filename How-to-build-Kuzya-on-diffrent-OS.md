![](https://github.com/PLLUG/kuzya/blob/development/src/images/Kuzya_about.png)

***
# If you were using OS Windows 
![](https://betanews.com/wp-content/uploads/2012/11/Windows-8-logo-300x300.png)

### Prerequisites
 * Microsoft Visual Studio 2017 Community (MVSC 2015_64bit)
 * Qt 5.9.x
 * Git Bash
 * [Git LFS](https://github.com/git-lfs/git-lfs/releases/tag/v2.2.1)
 * Python 2.7

### Compilation
1. Open Git Bash 
2. Go to working folder, for example:  ```$ cd D://Projects//Kuzya```
3. Clone your repository:  ```$ git clone https://github.com/PLLUG/kuzya.git```
4. Initialize submodule 3rdparty:  ```$ git submodule update --init```
5. Go to the repository where we have former with the file "generate.py", for example:  ```$ cd QT/SummerCamp/kuzya/src```
6. Run the `generate.py` with key `-v` and number build _(MAJ.MIN.MIC)_.  For example:  ```$ python generate.py -v 2.1.12```
7. Now you can compile **Kuzya**

***
# If you were using OS Linux
![](http://www.mandrakeitalia.org/sites/mandriva.ildn.net/files/avatar/picture-66.png)
### First things first — download application program Kuzya
1. Come in Git Bash and enter the command for know which folder you are working on:  ```~$ pwd```
2. Go to another folder, for example:  ```~$ cd QT/SummerCamp```
3. Clone your repository:  ```~$ git clone https://github.com/PLLUG/kuzya.git```
4. Check the status of the repository:  ```~$ git status```


### Second things second — download and іnstall Scintilla
1. Go to the repository where we have folder "3rdparty":  ```~$ cd kuzya/3rdparty```
2. Download the latest version Scintilla from the link:  ```~$ wget https://sourceforge.net/projects/pyqt/files/QScintilla2/QScintilla-2.10.1/QScintilla_gpl-2.10.1.zip```
3. Install the utility to unpack the Scintilla:  ```~$ sudo apt-get install unzip```
4. Unpacking Scintilla downloaded:  ```~$ unzip QScintilla_gpl-2.10.1.zip```
5. Go to the repository where we have to unpack file and build where we have folder with the file "qmake", for example:  ```~$ cd QScintilla_gpl-2.10.1/Qt4Qt5``` and run `qmake`.
6. Used for compiling code: ```~$make -j 4 ```
7. Install the Scintilla: ```~$sudo make install```

  *Note:  If any troubles appears, in 5 or(and) 6 step, try to perform it using Qt terminal. If trouble appears at step 7 You have to run Qt as _**root**_: ```~$ sudo ./<path_to_Qt>/Qt/Tools/QtCreator/bin/qtcreator ```


### Third things third — run Python script which specified version
1. Go to the repository where we have a folder with the file "generate.py", for example:  ```~$ cd kuzya/src```
2. Run the ```generate.py``` with key ```-v``` and number build _(MAJ.MIN.MIC)_.  For example:  ```$ python generate.py -v 2.1.12```
3. Now you can compile **Kuzya**
4. Run ```qmake```
5. Used for compiling code: ```~$make -j 4 ```
6. Install the Scintilla: ```~$sudo make install```
7. Run ***Kuzya***

*Note: If any troubles appears, in 4 or(and) 5 step, try to perform it using Qt terminal. If trouble appears at step 6 You have to run Qt as _**root**_: ```~$ sudo ./<path_to_Qt>/Qt/Tools/QtCreator/bin/qtcreator ```


***
# If you were using Mac OS X
![](https://s3.amazonaws.com/s-dmgextractor/res/i/blog/mavericks-virtual-machine-windows/mavericks-osx.png)
### First things first — download application program Kuzya
1. Come in Git Bash and enter the command for know which folder you are working on:  ```$ pwd```
2. Go to another folder, for example:  ```$ cd F://QT/SummerCamp```
3. Clone your repository:  ```$ git clone https://github.com/PLLUG/kuzya.git```
4. Check the status of the repository:  ```$ git status```



### Second things second — run Python script which specified version
1. Go to the repository where we have a folder with the file "generate.py", for example:  ```~$ cd kuzya/src```
2. Run the `generate.py` with key `-v` and number build _(MAJ.MIN.MIC)_.  For example:  ```$ python generate.py -v 2.1.12```
3. Now you can compile **Kuzya**