# SAM Build Instructions for Windows

Requirements:
- **Microsoft Visual Studio Community 2019** (VS 2019)
- **CMake**

These instructions are for building SAM for Windows with **Microsoft Visual Studio Community 2019** (VS 2019) from the C++ source code.

### 1. Install Requirements

#### CMake

Download CMake > 3.16 from [[https://cmake.org/download/]] and install. Make sure to select “Add CMake to the System Path for …”. Check that CMake was added to the system path by looking at the values in Environment Variables -> PATH. You should see an entry that includes CMake in it. If you don't see it, it can be set manually. First determine where cmake.exe is located on your machine (most likely “C:\Program Files\CMake\bin”. Next open Environment Variables, select "Path", and click the "edit" button. Click "new" and add the location of cmake.exe file. (See [5. Set Environment Variables](https://github.com/NREL/SAM/wiki/Windows-Build-Instructions#5-set-environment-variables) below for details on setting environmental variables.)

#### Visual Studio Community 2019

If you do not have VS 2019 installed on your computer, you can download it from  [[https://www.visualstudio.com/downloads/]]. Using VS 2019 requires a free Microsoft account, which you will be prompted to create or enter when you first start the program.

Run the installer and select the following three workloads: 

    1. Desktop development with C++

    2. Python development

    3. Linux development with C++ (for CMake)

If you have a different version of Visual Studio installed on your computer, you can install and run VS 2019 side-by-side with the other version.

### 2. Build wxWidgets 3.1.1

SAM's user interface uses wxWidgets 3.1.1. You will need to download Windows source code (as either a ZIP or 7Z file) for Version 3.1.1 from [[https://www.wxwidgets.org/downloads/]]. The latest version of wxWidgets may or may not work with SAM. wxWidgets Version 3.1.1 can be downloaded from [here](https://github.com/wxWidgets/wxWidgets/releases/tag/v3.1.1).

1. Start VS 2019.

2. Open the `build/msw/wx_vc14.sln` Visual Studio Solution file in the folder where you extracted the wxWidgets 3.1.1 files. There are project files for other versions of Visual Studio, so be sure to open the `vc14` file.

3. Build Debug and Release configurations for 64-bit platforms: In the VS toolbar, choose the configuration and platform, and then either press the F7 key, or choose **Build Solution** from the Build menu.

**Note.** If you only plan to build SAM for one platform, and do not plan to use Visual Studio for debugging, then you can just build a single release version to save time, for example, the Release configuration and 64-bit platform.

If a build fails, you may need to "retarget" the solution by right-clicking the solution name in the Solution Explorer and choosing **Retarget solution** from the shortcut menu (or from the Project menu) and select version 10.0 for the Windows SDK.

If the builds succeed, you should see one or all of the following folders in the `wxWidgets-3.1.1/build/msw` folder, each containing several folders and a handful of `.pch` files:

```
vc_x64_mswu (release x64)
vc_x64_mswud (debug x64)
```

### 3. Build Google Test

SAM's repositories contain dependencies on the Google Test framework [Google Test](https://github.com/google/googletest), which is a C++ unit-test framework.

1. Clone Google Test: ```git clone https://github.com/google/googletest.git```

2. In a new cmd.exe prompt, browse to the googletest folder: `cd ../googletest`

3. Create and go to a build directory: `mkdir build`, then `cd build`

4. Run CMake to produce Visual Studio project files: 
    ```
    cmake -G "Visual Studio 16 2019" -DCMAKE_CONFIGURATION_TYPES="Debug;Release" -DCMAKE_SYSTEM_VERSION=10.0 Dgtest_force_shared_crt=ON ..
    ```

5. Open the `googletest-distribution.sln` file in the build directory, build the Debug & Release configurations.

**Note.** If you only plan to build SAM for one platform, and do not plan to use Visual Studio for debugging, then you can just build a single version to save time, for example, the Release configuration and 64-bit platform.

If the builds succeed, you should see one or all of the following folders in the `googletest/build/lib` folder, each containing a `gtest.lib` and other build outputs:

```
Release
Debug
```

### 4. Clone or Download the Code Repositories

If you plan to contribute code to the repositories, use GitHub to clone the repositories to your computer. If you want to build your own versions of the software without contributing code, or just want to examine the source code, you can either clone the repositories using GitHub, or download zip files of the repositories and extract them instead.

The repositories required to build SAM are:

- [[https://github.com/nrel/lk]]
- [[https://github.com/nrel/wex]]
- [[https://github.com/nrel/ssc]]
- [[https://github.com/nrel/sam]]

The latest code is in the `Develop` branch of each repository. If you are contributing code, you should work with this branch. To build a specific version of SAM, you can check out a tag for that version. See [List of Tags for SAM Versions](https://github.com/NREL/SAM/wiki/List-of-Tags-for-SAM-Versions) for a list of tags for different versions of SAM, SSC, WEX and LK. 

For these instructions, we put those four repositories in separate folders named, `lk`, `wex`, `ssc`, and `sam` in a single parent folder called `sam_dev`. The build tools use the enviroment variables we set in the next step to find these folders, so you can organize them differently if you want. Be sure that you have both read and write permissions to the folders you use.

```
sam_dev/lk
sam_dev/wex
sam_dev/ssc
sam_dev/sam
```

### 5. Set Environment Variables

Environment variables store values for programs and processes on your computer. SAM's build tools use environment variables to determine where the files it needs are stored on your computer. Before building the projects, you should set the following environment variables to point to each of the project folders you created in Step 2, 3, and 4.

1. If Visual Studio is running, close it.

2. Use Windows to search for "Environment Variables," and open the System Properties window.

3. On the **Advanced** tab, click **Environment Variables**. The Environment Variables window shows two lists, one for user variables and one for system variables.

4. Under the user variables list, click **New**, and type values for the variable name and value. For example, if you put the LK repository in `F:\sam_dev\lk`, you would set the environment variable's name to "LKDIR" and its value to "F:\sam_dev\lk" (you do not need to type the quotes).

The following paths depend on where you cloned the SAM repositories in the previous step:

    * LKDIR = ...\sam_dev\lk

    * WEXDIR = ...\sam_dev\wex

    * SSCDIR = ...\sam_dev\ssc

    * SAMNTDIR = ...\sam_dev\SAM

    * SAMNRELDIR = ...\sam_dev\SAM-private

Create the following variables to point to the Google Test, wxWidgets and CMake folders:

    * GTEST = ...\googletest

    * GTEST_LIB = ...\googletest

    * WXMSW3 = ...\wxWidgets-3.1.1

    * CMAKEBUILDDIR = ...\build\

### 6. Build the projects

Before you build SAM, create a build folder and a CMakeLists file:

1. In the folder that contains your SAM repositories (`sam_dev` in our example), create a folder named `build`.

2. Use a text editor to create `CMakeLists.txt` with the following contents:

```
cmake_minimum_required(VERSION 3.12)

set(CMAKE_OSX_DEPLOYMENT_TARGET "10.9" CACHE STRING "Minimum OS X deployment version")
if (UNIX AND NOT CMAKE_C_COMPILER)
	set(CMAKE_C_COMPILER gcc)
	set(CMAKE_CXX_COMPILER g++)
endif()


if(MSVC)
	set(CMAKE_CONFIGURATION_TYPES "Debug;Release" CACHE STRING "Debug and Release Builds Configured" FORCE)
endif()

Project(system_advisor_model)

add_subdirectory(lk)
add_subdirectory(wex)
add_subdirectory(ssc)
add_subdirectory(sam)

```

You should now have a folder structure for SAM that looks like this (for our example, this would be the contents of the `sam_dev` folder:

```
build
lk
sam
ssc
wex
CMakeLists.txt
```

Now, run CMake to create a Visual Studio solution file:

1. Open a command window, and go to the `build` folder you created above.

2. Run the following CMake command:

```
cmake -G "Visual Studio 16 2019" -A x64 -DCMAKE_CONFIGURATION_TYPES="Debug;Release" -DCMAKE_SYSTEM_VERSION=10.0 -Dgtest_force_shared_crt=ON ....
```

When CMake finishes, the build folder should have a `system_advisor_model.sln` file with supporting files and a folder for each SAM repository.

If you get build errors about missing files, check the environment variables to makes sure they are correctly named and point to the correct folders.

Finally, build SAM in VS Community 2019:

1. Start VS Community 2019.

2. On the **File** menu, click **Open**, **Project/Solution** and open the `...\build\system_advisor_model.sln` solution file.

2. Select Build->Batch build and all configurations and build

#### Notes

* The built binaries are in `...\SAM\deploy`.

* The tests and individual project binaries are in the corresponding `...\build` folders

* The git commits and pulls are done from the individual repo working copies.

* The cmake regeneration in [6. Build the projects] only has to be done if cpp files are added or removed from individual CMakeLists.txt files in each of the subfolders.

### 7. Test the build

After you have built the project, test the build by starting SAM and running a simulation.

1. In the `...\sam_dev\SAM` folder, go to `deploy\x64`, and run `sam.exe`. Note that the executable *is not* in the `...\sam_dev\build` folder.

2. After SAM starts, on SAM's Welcome page, click **Start a new project**.

3. Choose **Photovoltaic (detailed)** and **Residential (distributed)**.

4. Click **Simulate** at the bottom left of the SAM window. SAM should run a simulation and display results.

5. Click **Macros** under the **Simulate** button, click one of the macro names, and click **Run macro** or **View code**. The macro should and you should see the macro code, indicating that LK built correctly.

6. On the Location and Resource page, click **View data**. A DView window should open indicating that the WEX project DView built correctly. (SAM also uses DView to display data on the Results page.)
