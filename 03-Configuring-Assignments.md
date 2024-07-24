Our assignments contain specific and unique configuration files which make our ARM Cross-Compiler Toolchain setup universal. The steps on this page apply to all of our assignments.

## Opening exercises

Each week organizes itself by exercises. Each exercise is contained in a folder _specific to that exercise_. For example, our `space-rock-surprise` week's in-class activities consist of `3` folders:

* `hello_world`
* `basic_addition`
* `moon_rocks`

To work on any one of these exercises, you will need to open each folder in `VSCode` by choosing the `Open Folder` button from the `File` menu and selecting the correct folder.

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/0b4f666d-8076-4040-bf80-7a74484f13d0)

The resulting `VSCode` sessions should contain _only the files for that exercise_. For example, the `hello_world` exercise should appear as:

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/29f90703-e1a3-445c-88fe-6e8f9d0af7a5)

## The .vscode folder

Each exercise contains build files which help construct the specific program(s) contained for the given activity. These are contained in the folder's `.vscode` subfolder. During system configuration this semester, we may have set various properties to values specific to your system. As such, there's one rule here:

* when you start an exercise, _overwrite_ the `.vscode` folder with the `.vscode` folder from _your last working assignment build_