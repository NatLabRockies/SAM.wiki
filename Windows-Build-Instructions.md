These instructions are for setting up your computer to build the Windows version of SAM from the C++ code repositories. The entire setup process should take between one and two hours. Once your computer is set up, it should take several minutes to build SAM.

## Overall Steps

1. Download and install Visual Studio Community 2019.

2. Download and build wxWidgets 3.1.5.

3. Download and install CMake 3.19 or higher.

4. Clone and build Google Test (requires CMake).

5. Clone SAM repositories.

6. Set environment variables.

7. Run CMake to generate SAM VS 2019 project files.

8. Build SAM.

9. Test the build.

## 1. Download and Install Visual Studio Community 2019

If you do not have Visual Studio Community 2019 (VS 2019) installed on your computer, download it from [https://www.visualstudio.com/downloads/](https://linkify.me/2P4zm87). 

Using VS 2019 requires a free Microsoft account, which you will be prompted to create or enter when you first start the program.

Run the installer and select the following three workloads: 

* Desktop development with C++

* Python development

* Linux development with C++ (for CMake)

If you have a different version of Visual Studio installed on your computer, you can install and run VS 2019 side-by-side with the other version.

## 2. Download and Build wxWidgets 3.1.5

SAM's user interface uses wxWidgets 3.1.5, which is the latest development release as of April 14, 2021. Other versions of wxWidgets may or may not work with SAM. It is available at [https://www.wxwidgets.org/downloads/](https://linkify.me/AFlPvi2). 

1. Download the Windows source code either as a ZIP or 7Z file for Version 3.1.5 from [https://github.com/wxWidgets/wxWidgets/releases/tag/v3.1.5](https://linkify.me/8b29q3W), and extract the files to a folder, for example `c:\wxWidgets-3.1.5`.

2. Start VS 2019 and open the `c:\wxWidgets-3.1.5\build\msw\wx_vc16.sln` solution file. There are project files for other versions of Visual Studio, so be sure to open the `vc16` file.

3. Build x64 Debug and Release configurations: In the VS 2019 toolbar, choose the configuration and platform, and then either press the F7 key, or choose **Build Solution** from the Build menu.

If the build fails, you may need to "retarget" the solution by right-clicking the solution name in the Solution Explorer and choosing **Retarget solution** from the shortcut menu (or from the Project menu) and select version 10.0 for the Windows SDK.

If the builds succeed, you should see a folder for each configuration you built in the `c:\wxWidgets-3.1.5\build\msw` folder, each containing several folders and a handful of `.pch` files:

```
vc_x64_mswu
vc_x64_mswud
```

## 3. Download and Install CMake 3.19 or higher

SAM uses CMake to automatically generate build files for Windows, Linux, and Mac.

1. Download and install CMake 3.19 or higher from [https://cmake.org/download/](https://linkify.me/YGsY7mm) with the **Add CMake to the System Path for …** option selected.

When the installation finishes, verify that CMake was added to the Windows system path.

## 4. Clone and Build Google Test

SAM's repositories contain dependencies on the [Google Test](https://github.com/google/googletest) C++ unit-test framework.

1. Clone Google Test from [[https://github.com/google/googletest.git]]. Please clone commit `b85864c64758dec007208e56af933fc3f52044ee` until issue https://github.com/NREL/ssc/issues/806 is resolved.

2. Create a `build` folder in the `googletest` folder.

4. Open a command window and go to the `...\googletest\build` folder.

5. Run CMake to generate Visual Studio project files: 

    ```
    cmake -G "Visual Studio 16 2019" -DCMAKE_CONFIGURATION_TYPES="Debug;Release" -DCMAKE_SYSTEM_VERSION=10.0 -Dgtest_force_shared_crt=ON ..
    ```

    If CMake succeeeds, you should see the `...\googletest\build\gtest.sln` file.

5. In VS 2019, open the `gtest.sln` file and build Debug and Release configurations.

    If the builds succeed, you should see one or all of the following folders in the `...\googletest\build\lib` folder, each containing a `gtest.lib` and other build outputs:

    ```
    Release
    Debug
    ```

## 5. Clone SAM Code Repositories

    The repositories required to build SAM are LK, WEX, SSC, and SAM:

- [[https://github.com/nrel/lk]]
- [[https://github.com/nrel/wex]]
- [[https://github.com/nrel/ssc]]
- [[https://github.com/nrel/sam]]

The latest code is in the Develop branch of each repository. If you are contributing code, you should work from this branch. To build a specific version of SAM, you can check out a tag for that version. See [List of Tags for SAM Versions](https://github.com/NREL/SAM/wiki/List-of-Tags-for-SAM-Versions) for a list of tags for different versions of SAM, SSC, WEX and LK. 

1. Create a parent folder to store the repositories, for example `...\sam_dev`.

2. Clone each repository into the parent folder.

    ```
    ...\sam_dev\lk
    ...\sam_dev\wex
    ...\sam_dev\ssc
    ...\sam_dev\sam
    ```

## 6. Set Environment Variables

SAM's build tools use Windows environment variables to determine where the files it needs are stored on your computer.

> **Note.** This step is only required the first time you build SAM, or if you move or rename repository folders.

1. Close any open Command windows and Visual Studio if it is running.

2. Open the Windows System Properties window, and on the **Advanced** tab, click **Environment Variables**.

3. Under the user variables list, click **New**, and type values for the variable name and value for each item in the table below.

    For example, if you put the LK repository in `c:\sam_dev\lk`, you would set the environment variable's name to "LKDIR" and its value to "c:\sam_dev\lk" (you do not need to type the quotes).

   <table>
   <tr><td>LKDIR</td><td>...\sam_dev\lk</td></tr>
    <tr><td>WEXDIR</td><td>...\sam_dev\wex</td></tr>
    <tr><td>SSCDIR</td><td>...\sam_dev\ssc</td></tr>
    <tr><td>SAMNTDIR</td><td>...\sam_dev\SAM</td></tr>
    <tr><td>SAMNRELDIR*</td><td>...\sam_dev\SAM-private</td></tr>
   </table>
   
    \*The SAMNRELDIR environment variable is only required if you are building an official NREL version of SAM.

4. Create the following variables to point to the Google Test, wxWidgets and CMake folders:

    <table>
    <tr><td>GTEST</td><td>...\googletest</td></tr>
    <tr><td>GTEST_LIB</td><td>...\googletest</td></tr>
    <tr><td>WXMSW3</td><td>...\wxWidgets-3.1.5</td></tr>
    <tr><td>CMAKEBUILDDIR</td><td>...sam_dev\build</td></tr>
    </table>

5. Close the System Properties window.

## 7. Run CMake to Generate SAM VS 2019 Project Files

> **Note.** This step is only required the first time you build SAM or if you have added or removed `.cpp` source files from the `CMakeLists.txt` file for LK, WEX, SSC, or SAM.

1. Use a text editor to create `CMakeLists.txt` in the SAM parent folder (`...\sam_dev\CMakeLists.txt` in our example) with the following contents:

    ```
    option(SAM_SKIP_TOOLS "Skips the sdktool and tcsconsole builds" OFF)
    option(SAM_SKIP_TESTS "Skips building tests" OFF)
    option(SAMAPI_EXPORT "Export of ssc binaries to the SAM_api directory; for Unix, compile ssc libraries for SAM_api" ON)
    option(SAM_SKIP_AUTOGEN "Skips the automatic regeneration of SAMAPI files from export_config" ON)

    cmake_minimum_required(VERSION 3.19)
    
    Project(system_advisor_model VERSION 1.0.0)
    
    add_subdirectory(lk)
    add_subdirectory(wex)
    add_subdirectory(ssc)
    add_subdirectory(sam)
    
    ```
    
    There are four CMake options used for build settings:
    
    `SAM_SKIP_TOOLS` allows skipping sandboxes and the tcsconsole executables. Off by default.
    
    `SAM_SKIP_TESTS` allows skipping the Test project in SSC. Off by default.
    
    `SAMAPI_EXPORT` turns on the SAM api project for producing PySAM files. On by default.
    
    `SAM_SKIP_AUTOGEN` allows skipping re-generation of the SAM api files. On by default. If you will be making development versions of PySAM, this should be OFF.


2. Create a folder named `build` in the SAM parent folder (`...\sam_dev\build`). You should now have a directory structure for SAM that looks like this (for our example, this would be the contents of `...\sam_dev`):

    ```
    build
    lk
    sam
    ssc
    wex
    CMakeLists.txt
    ```

3. Open a command window, and go to the `build` folder you created above.

4. Run the following CMake command, where all four of the CMake options listed in part 1 will be set to default values:

    ```
    cmake -G "Visual Studio 16 2019" -DCMAKE_CONFIGURATION_TYPES="Debug;Release" -DCMAKE_SYSTEM_VERSION=10.0 .. 
    ```

    To change any of the default options, such as for building development versions of PySAM, set the CMake option:

    ```
    cmake -G "Visual Studio 16 2019" -DCMAKE_CONFIGURATION_TYPES="Debug;Release" -DCMAKE_SYSTEM_VERSION=10.0 -DSAM_SKIP_AUTOGEN=OFF .. 
    ```

    When CMake finishes, you should see `...\build\system_advisor_model.sln` file, with supporting files and a folder for each SAM repository in the build folder.

    If you get build errors about missing files, check the environment variables to makes sure they are correctly named and point to the correct folders.

    If you are running CMake to generate a new solution file after creating or removing .cpp files from the LK, WEX, SSC or SAM repositories, go to the `...\sam_dev` folder, and use the following commands from a command window or batch (.bat) file to clean up before running CMake:

    ```
    rmdir /Q/S build
    mkdir build
    cd build
    ```

    Then re-run the cmake command.

5. (Optional, but recommended): [Add an .editorconfig file](https://github.com/NREL/SAM/wiki/Code-Formatting-Using-Visual-Studio) to the ...\sam_dev folder to ensure your code is formatted consistently with project standards.

## 8. Build SAM

1. Start VS 2019 and open the `...\build\system_advisor_model.sln` solution file.

2. On the **Build** menu, click **Batch Build** and then **Select All**. *

3. Click **Build**.

> **Notes**
> 
> * The executable files and libraries required to run SAM in `...sam_dev\SAM\deploy\x64`, not in the build folder.
> 
> * The files for LK, WEX, and SSC in the `...sam_dev\build` folders for each repository, for example `sam_dev\build\lk\Release`.
> 
> * LK, WEX, SSC, and SAM each have their own repository in GitHub.com, so changes should be committed to each repository.

* If you selected the non-default build options (such as -DSAM_SKIP_AUTOGEN=OFF) choosing "select all" in step 2 can be time consuming for every build. For most builds, it is sufficient just to build SSC, SAM, and the unit tests. A partial example of this is shown below:

![Visual studio batch build interface showing just SAM selected.](https://github.com/NREL/SAM/blob/gh-pages/wiki_images/batch_build_example.png)

Prior to making a pull request that adds or changes default values, it is important to generate the defaults for PySAM and run export_config and SAM_api. For these options, only select the "Release" build case. Selecting both debug and release is redundant (there is no export_configd.exe, for example), and can cause conflicts when both jobs try to run simultaneously.

## 9. Test the build

After you have built the project, test the build by starting SAM and running a simulation.

1. Go to `...\sam_dev\SAM\deploy\x64` and run `sam.exe`.

2. After SAM starts, on SAM's Welcome page, click **Start a new project**.

3. Choose **Photovoltaic (Detailed PV Model)** and **Distributed (Residential Owner)**.

4. Click **Simulate** at the bottom left of the SAM window. SAM should run a simulation and display results.

5. Click **Macros** under the **Simulate** button, click one of the macro names, and click **Run macro** or **View code**. The macro should and you should see the macro code, indicating that LK built correctly.

6. On the Location and Resource page, click **View data**. A DView window should open indicating that the WEX project DView built correctly. (SAM also uses DView to display data on the Results page.)
