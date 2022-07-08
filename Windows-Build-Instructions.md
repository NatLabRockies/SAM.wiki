These instructions are for setting up your computer to build the Windows version of SAM from the C++ code repositories. The entire setup process should take between one and two hours. Once your computer is set up, it should take several minutes to build SAM.

## Overall Steps

1. Download and install Visual Studio Community 2019.

2. Download and build wxWidgets 3.1.5.

3. Download and install CMake 3.19 or higher.

4. Clone and build Google Test (requires CMake).

5. Clone SAM repositories.

6. Set environment variables.

7. Run CMake to generate SAM project files for Visual Studio.

8. Build SAM.

9. Test the build.

## 1. Download and Install Visual Studio Community 2019

If you do not have Visual Studio Community 2019 (VS 2019) installed on your computer, download it from [https://visualstudio.microsoft.com/]. 

Using VS 2019 requires a free Microsoft account, which you will be prompted to create or enter when you first start the program.

Run the installer and select the following three workloads: 

* Desktop development with C++

* Python development

* Linux development with C++ (for CMake)

If you have a different version of Visual Studio installed on your computer, you can install and run VS 2019 side-by-side with the other version.

## 2. Download and Build wxWidgets 3.1.5

SAM's user interface uses wxWidgets 3.1.5, the latest development release as of April 14, 2021. Other versions of wxWidgets may or may not work with SAM. Links for downloading different versions of wxWidgets are at [https://www.wxwidgets.org/downloads/](https://www.wxwidgets.org/downloads/). 

1. Download the Windows source code either as a ZIP or 7Z file for Version 3.1.5 from [https://github.com/wxWidgets/wxWidgets/releases/tag/v3.1.5](https://github.com/wxWidgets/wxWidgets/releases/tag/v3.1.5), and extract the files to a folder on your computer, for example `c:\wxWidgets-3.1.5`.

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

1. Download and install CMake 3.19 or higher from [https://cmake.org/download/](https://cmake.org/download/) with the **Add CMake to the System Path for …** option selected.

When the installation finishes, verify that CMake was added to the Windows system path.

## 4. Clone and Build Google Test

SAM's repositories contain dependencies on the [Google Test](https://github.com/google/googletest) C++ unit-test framework.

1. Clone Google Test from [https://github.com/google/googletest.git](https://github.com/google/googletest.git). 

    Please clone commit `b85864c64758dec007208e56af933fc3f52044ee` until issue https://github.com/NREL/ssc/issues/806 is resolved.

2. Create a `build` folder in the `googletest` folder.

4. Open a command window and go to the `...\googletest\build` folder.

5. Run CMake to generate Visual Studio project files: 

    ```
    cmake -G "Visual Studio 16 2019" -DCMAKE_CONFIGURATION_TYPES="Debug;Release" -DCMAKE_SYSTEM_VERSION=10.0 -Dgtest_force_shared_crt=ON ..
    ```

    If CMake succeeds, you should see the `...\googletest\build\gtest.sln` file.

5. In VS 2019, open the `gtest.sln` file and build Debug and Release configurations.

    If the builds succeed, you should see one or all of the following folders in the `...\googletest\build\lib` folder, each containing a `gtest.lib` and other build outputs:

    ```
    Release
    Debug
    ```

## 5. Clone SAM Code Repositories

The repositories required to build SAM are LK, WEX, SSC, and SAM:

https://github.com/nrel/lk

https://github.com/nrel/wex

https://github.com/nrel/ssc

https://github.com/nrel/SAM

If you have access to the SAM-private repository to build official NREL versions of SAM:

https://github.com/nrel/SAM-private

Notes about the repositories:

* The latest code is in the Develop branch of each repository. If you are contributing code, you should work from this branch. To build a specific version of SAM, you can check out a tag for that version. See [List of Tags for SAM Versions](https://github.com/NREL/SAM/wiki/List-of-Tags-for-SAM-Versions) for a list of tags for different versions of SAM, SSC, WEX and LK.

* The SAM repository contains code for SAM's user interface, SSC for the underlying performance and fincancial models, WEX for custom user interface enhancements to WxWidgets, and LK for SAM's built-in LK scripting language. Your contribution may involve committing code to one or more of those repositories.

1. Create a parent folder to store the repositories, for example `...\sam_dev`.

2. Clone each repository into the parent folder.

    ```
    ...\sam_dev\lk
    ...\sam_dev\wex
    ...\sam_dev\ssc
    ...\sam_dev\sam
    ```

    If you have access to the SAM-private repository to build official NREL versions of SAM:

    ```
    ...\sam_dev\sam-private
    ```

## 6. Set Environment Variables

SAM's build tools use Windows environment variables to determine where the files it needs are stored on your computer.

**Note.** This step is only required the first time you build SAM, or if you move or rename repository folders.

1. Close any open Command windows and Visual Studio if it is running.

2. Open the Windows System Properties window, and on the **Advanced** tab, click **Environment Variables**, or type "env" in the Windows search bar and click **Edit the system environment variables**.

3. Under the user variables list, click **New**, and type values for the variable name and value for each item in the table below.

    For example, if you put the LK repository in `c:\sam_dev\lk`, you would set the environment variable's name to "LKDIR" and its value to "c:\sam_dev\lk" (you do not need to type the quotes).

   <table>
   <tr><td>LKDIR</td><td>...\sam_dev\lk</td></tr>
    <tr><td>WEXDIR</td><td>...\sam_dev\wex</td></tr>
    <tr><td>SSCDIR</td><td>...\sam_dev\ssc</td></tr>
    <tr><td>SAMNTDIR</td><td>...\sam_dev\sam</td></tr>
    </table>

    If you have access to the SAM-private repository to build official NREL versions of SAM:

    <table>
    <tr><td>SAMNRELDIR</td><td>...\sam_dev\SAM-private</td></tr>
   </table>
   
4. Create the following variables to point to the Google Test, wxWidgets and CMake folders:

    <table>
    <tr><td>GTEST</td><td>...\googletest</td></tr>
    <tr><td>GTEST_LIB</td><td>...\googletest</td></tr>
    <tr><td>WXMSW3</td><td>...\wxWidgets-3.1.5</td></tr>
    <tr><td>CMAKEBUILDDIR</td><td>...sam_dev\build</td></tr>
    </table>

    The GTEST and GTEST_LIB environment variables should point to the folder that contains `CMakeLists.txt` and `REAME.md` along with several folders including `build`, `cmake`, `docs`, etc. This may be a path with two "googletests" like `...\googletest\googletest`.

5. Close the System Properties window.

## 7. Run CMake to Generate SAM VS 2019 Project Files

**Note.** This step is required the first time you build SAM, and after adding or removing `.cpp` source files from the `CMakeLists.txt` file for the LK, WEX, SSC, or SAM repositories.

1. Use a text editor to create `CMakeLists.txt` in the SAM parent folder (`...\sam_dev\CMakeLists.txt` in our example) with the following contents:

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
    
    option(SAMPRIVATE "Release build of SAM" OFF)
    
    
    add_subdirectory(lk)
    add_subdirectory(wex)
    add_subdirectory(ssc)
    add_subdirectory(sam)
    if (SAMPRIVATE)
        add_subdirectory(SAM-private)
        add_subdirectory(SAM-private/webupd)
    endif()
    ```
    
2. Open a terminal window, and create a folder named `build` in the SAM parent folder (`...\sam_dev\build`). 

    ```
    cd path/to/sam_dev
    mkdir build
    ```
    
    If this is not your first time building SAM and you want to remove an older build (it is not necessary to remove the older build unless you are having problems building or after re-running cmake because you added .cpp files to one of the repositories):

    ```
    cd path/to/sam_dev
    rmdir /Q/S build
    mkdir build
    ```

    You should now have a directory structure for SAM that looks like this (for our example, this would be the contents of `...\sam_dev`):

    ```
    build
    lk
    sam
    ssc
    wex
    CMakeLists.txt
    ```

3. Go to the `build` folder you created above.

    ```
    cd build
    ```

4. Run the following CMake command to build Visual Studio files for SAM and its supporting projects:

    ```
    cmake -G "Visual Studio 16 2019" -DCMAKE_CONFIGURATION_TYPES="Debug;Release"  -DSAM_SKIP_AUTOGEN=0 -DSAMAPI_EXPORT=1 -DSAMPRIVATE=0 -DCMAKE_SYSTEM_VERSION=10.0 ..
    ```

    If you have access to the SAM-private repository to build official NREL versions of SAM and have cloned the SAM-private repository above, set `-DSAMPRIVATE=1` to include projects for both SAM open source (SAMOS) and the official NREL version of SAM (SAM) in the solution.

    Options (Note the letter "D" precedes each option in the cmake command):

    * MAKE_CONFIGURATION_TYPES *Options to build debug, release, or both versions.*

        "Debug" = build files a debug version

        "Release" = build files for a release version

        "Debug;Release" = build both

    * SAM_SKIP_AUTOGEN *Skip automatic regeneration of SAMAPI files from export_config. If you aren't building files for PySAM you set `DSAM_SKIP_AUTOGEN=1` to save build time.*

        1 = skip

        0 = regenerate files

    * SAMAPI_EXPORT *Export SSC binaries to SAM_api directory for PySAM. (Unix also compiles libraries for SAM_API). If you aren't building files for PySAM, set `-DSAMAPI_EXPORT=0` for shorter build times.*

        1 = export binaries

        0 = no export

    * SAMPRIVATE *Build solution file for official NREL release version of SAM.  Only set this to 1 if you are building an official NREL release and have access to the private SAM-private repository.*

        1 = build private and open source

        0 = build open source only

    * CMAKE_SYSTEM_VERSION *CMake version number.*
    

    When CMake finishes, you should see `...\build\system_advisor_model.sln` Visual Studio solution file, with supporting files and a folder for each SAM repository in the build folder.

    If you get build errors about missing files, check the environment variables to makes sure they are correctly named and point to the correct folders.

5. (Optional, but recommended): [Add an .editorconfig file](https://github.com/NREL/SAM/wiki/Code-Formatting-Using-Visual-Studio) to the ...\sam_dev folder to ensure your code is formatted consistently with project standards.

## 8. Build SAM

1. Start VS 2019 and open the `...\build\system_advisor_model.sln` solution file.

2. In most cases, you only need to build the SAMOS project: Set SAMOS as the startup project in the Solution Explorer (right-click SAMOS, then choose **Set as Startup Project**), then choose Release or Debug from the toolbar at the top of the window, and choose **Build** from the Build menu (or press ctrl+shift+B). This builds an executable version of SAM from the SAM, SSC, WEX, and LK projects.

    If you have access to the SAM-private repository to build official NREL versions of SAM and used the `SAMPRIVATE = 1` option in the `cmake` command above, there will be two projects: SAMOS is the open source version of SAM, and SAM is the official NREL version of SAM.

    To build all of the projects with executables for SAM, SDKtool, TCSConsole and generate files for the SAM API (PySAM), set ALL_BUILD as the startup project and use batch build to build all projects.

    By default the startup project is set to ALL_BUILD. To change it to another project, right-click the project in the Solution Explorer and choose **Set as Startup Project**.


    You can use batch build to choose what projects to build: On the **Build** menu, click **Batch Build** and then check the projects to build, or click **Select All** to build all projects, and click **Build**. Building all of the projects takes considerably more time than just building SAMOS, and creates a large number of files for the SAM API (PySAM) that you may not need.

    ![Visual studio batch build interface showing just SAM selected.](https://github.com/NREL/SAM/blob/gh-pages/wiki_images/batch_build_example.png)

    If your contribution involves adding or changing default values of inputs, you should include export_config and SAM_api in your builds to update the default values in files for PySAM. This requires `-DSAM_SKIP_AUTOGEN=0` and `-DSAMAPI_EXPORT=1` in your cmake command above so that the projects are available in your Visual Studio solution. You only need to build a Release version for this to avoid conflicts when both jobs try to run simultaneously. (Building Debug and Release versions is redundant for this purpose, there is no export_configd.exe, for example.)

## 9. Run SAM

After you have built the solution, test the build by starting SAM and running a simulation.

1. For the open source version of SAM (SAMOS), go to `...\sam_dev\SAM\deploy\x64`.

    For the official NREL version of SAM (SAM), go to `...\SAM-private\build_windows\deploy\x64`.

2. Depending on which version of SAM you built in Visual Studio, run `sam.exe` for the Release build, `samd.exe` for the Debug build.

2. To test basic functionality:

    After SAM starts, on SAM's Welcome page, click **Start a new project**.

    Choose **Photovoltaic (Detailed PV Model)** and **Distributed (Residential Owner)**.

    Click **Simulate** at the bottom left of the SAM window. SAM should run a simulation and display results.

    Click **Macros** under the **Simulate** button, click one of the macro names, and click **Run macro** or **View code**. The macro should and you should see the macro code, indicating that LK built correctly.

    On the Location and Resource page, click **View data**. A DView window should open indicating that the WEX project DView built correctly. (SAM also uses DView to display data on the Results page.)
