Now that [`build.sh`][build] is sufficiently generic, it can be used for any TADS3 project. There are many improvements over the usual `*.t3m` approach: it recursively finds all source files, generates `*.t3m` files for both chararray and web builds, and can optionally send the game to [QTads][] instead of `frob`.

The variable `$NAME` should be changed to whatever you want your output `*.t3` files to be called, i.e., the name of your project, and it would probably be convenient to remove the file extension so you don't have to type it every time you want to `. build [-bcdhqrw]` your project.

There are some flags, which allow you to customize the behaviour, e.g., `--clean` the object and symbol files, or `-q` run in [QTads][] instead of `frob`. The rest of the flags are below.

```
usage: . build [-bcdhqrw]

options:
    -b, --build    clean, compile and run
    -c, --clean    clean build files
    -d, --debug    compile debug version
    -h, --help     displays this help text
    -q, --qtads    runs the build via QTADS.
    -r, --run      runs the console build
    -w, --web      runs the web build
```

To use this shell script at all, you need to have [TADS3][] installed (e.g., `t3make` and `frob`), and if you want to use the `--qtads` flag, you probably need to be running OS X, and [QTads][] should exist somewhere on your hard drive.

[build]: <https://github.com/evan-erdos/CMU.ADV/blob/master/build>
[TADS3]: <http://www.tads.org/tads3.htm>
[QTads]: <http://qtads.sourceforge.net>

---

This enforces a pretty specific file hierarchy, but if you're clever enough to be fooling with shell scripts, you can do whatever you want. Currently, the build script expects your project to be organized as such:

```
Project
 |
 +-- build.sh 
 |
 +-- obj
 |  |
 |  |-- cmd
 |  |  |
 |  |  +-- another_file.t3o
 |  |  +-- another_file.t3s
 |  |  +-- deep_source_file.t3o
 |  |  +-- deep_source_file.t3s
 |  |  +-- project_name_cmd.t3m
 |  |  +-- source_file.t3o
 |  |  +-- ...
 |  |
 |  |-- web
 |  |  |
 |  |  +-- another_file.t3o
 |  |  +-- another_file.t3s
 |  |  +-- deep_source_file.t3o
 |  |  +-- deep_source_file.t3s
 |  |  +-- project_name_cmd.t3m
 |  |  +-- source_file.t3o
 |  |  +-- ...
 |    
 +-- src
 |  |
 |  +-- another_file.t
 |  +-- source_file.t
 |  |  
 |  |-- whatever subdirectory
 |  |  |
 |  |  +-- deep_source_file.t
 |    
 +-- tgt
 |  |  
 |  +-- project_name_cmd.t3
 |  +-- project_name_web.t3
 |  +-- webprefs.txt
```

The contents of `obj/` and `tgt/` will be created when generating and compiling, you don't need to worry about them. The important part is that your source files belong in `src/` or any of its subdirectories. Also, if you are using any `*.h` header files with your TADS3 project, they (for now) must be directly in `src/`. 

Ok, got all that? Good. Go write a novel.
