## (K)Ubuntu   
### From repositories   
1. Select a target directory (e.g. `/opt`)
2. Download the source files of QtCreator from repositories:
    * `apt-get source qtcreator` - download sources
    * `sudo apt-get build-dep qtcreator` - install dependencies
3. Clone QtCreatorD repository   
    `git clone https://github.com/GoldMax/QtCreatorD.git`  
4. Copy the `deditor` and `dprojectmanager` directories into the `src/plugins` folder of the QtCreator directory (in my case, `qtcreator-3.0.1`)  
    `cp -a QtCreatorD/deditor qtcreator-3.0.1/src/plugins`  
    `cp -a QtCreatorD/dprojectmanager qtcreator-3.0.1/src/plugins`  
5. Add the `deditor` and `dprojectmanager` SUBDIRS references at the end of `src/plugins/plugins.pro` file   
    `echo -e "\nSUBDIRS += \\ \n deditor \\ \n dprojectmanager \n" >> qtcreator-3.0.1/src/plugins/plugins.pro`   
6. Make    
    `cd qtcreator-3.0.1/src`   
    `qmake -r`   
    `make`   
    Note: if `make` halted with error `cannot find -lqbscore`, just copy all files from `src/shared/qbs/lib` into the `lib/qtcreator` directory and run `make` again.
7. For support of autocompletion need install [DCD](https://github.com/Hackerpilot/DCD.git) and add path to it into the PATH.