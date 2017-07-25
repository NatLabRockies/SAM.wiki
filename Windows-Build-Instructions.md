# SAM Build Instructions for Windows

### 1. Install Visual Studio Express 2013 for Windows Desktop with Update 5

These instructions are for building SAM with **Microsoft Visual Studio 2013 Express for Windows Desktop with Update 5** (VS 2013 Express), which is an older version of Microsoft's free integrated development environment (IDE). Using this version of Visual Studio will ensure that all of SAM's components build correctly. 

**Note.** We are in the process of making the changes necessary for SAM to build in the latest version of Visual Studio Community, and will revise these instructions when that work is complete.

If you have a different version of Visual Studio installed on your computer, you can install and run VS 2013 Express side-by-side with the other version.

If you do not have VS 2013 Express installed on your computer, you can download it from the list of older versions at [[https://www.visualstudio.com/downloads/]]. Scroll to the bottom of the page and follow the link to older versions. The download requires a free Microsoft account with Visual Studio Dev Essentials. This [direct link](https://my.visualstudio.com/Downloads?q=visual%20studio%202013&wt.mc_id=o~msft~vscom~older-downloads) worked as of July 2017.

### 2. Build wxWidgets 3.1.0

SAM's user interface uses wxWidgets 3.1.0. You will need to download Windows source code (as either a ZIP or 7Z file) for Version 3.1.0 from [[https://www.wxwidgets.org/downloads/]].

1. Start VS 2013 Express.

2. Open the `build/msw/wx_vc12.sln` Visual Studio Solution file in the folder where you extracted the wxWidgets 3.1.0 flies. There are project files for other versions of Visual Studio, so be sure to open the `vc12` file.

3. Build Debug and Release configurations for both 32-bit and 64-bit platforms: In the VS 2013 Express toolbar, choose the configuration and platform, and then either press the F7 key, or choose **Build Solution** from the BUILD menu.

If the builds succeed, you should see the following folders in the `wxWidgets-3.1.0/build/msw` folder:

```
vc_mswu
vc_mswud
vc_x64_mswu
vc_x64_mswud
```

### 3. Clone or Download the Code Repositories

If you plan to contribute code to the repositories, use Github to clone the repositories to your computer. If you want to build your own versions of the software without contributing code, or just want to examine the source code, you can either clone the repositories using Github, or download zip files of the repositories and extract them instead.

The repositories required to build SAM are:

- [[https://github.com/nrel/lk]]
- [[https://github.com/nrel/wex]]
- [[https://github.com/nrel/ssc]]
- [[https://github.com/nrel/sam]]

You may want to put those four repositories in a single folder on your computer, for example, put them all in a folder named `SAM_dev` that contains the four folders `lk`, `wex`, `ssc`, and `sam`. Be sure that you have both read and write permissions to these folders. Then you would have four folders as follows:

- LK: `.../SAM_dev/lk`
- WEX: `.../SAM_dev/wex`
- SSC: `.../SAM_dev/ssc`
- SAM: `.../SAM_dev/sam`

### 4. Set Environment Variables

Environment variables store values for programs and processes on your computer. SAM's build tools use five environment variables to determine where the files it needs are stored on your computer. Before building the projects, you should set the following environment variables to point to each of the four folders you created in Step 3.

<table>
<tr>
<th>Name</th><th>Value (Folder Path)</th>
</tr>
<tr>
<td>WXMSW3</td><td>wxWidgets 3.1.0</td>
</tr><tr>
<td>LKDIR</td><td>LK</td> 
</tr><tr>
<td>WEXDIR</td><td>WEX</td> 
</tr><tr>
<td>SSCDIR</td><td>SSC</td> 
</tr><tr>
<td>SAMNTDIR</td><td>SAM</td> 
</tr></table>

#### Set the environment variables by hand:

1. If Visual Studio is running, close it.

2. Use Windows to search for "Environment Variables," and open the System Properties window.

3. On the **Advanced** tab, click **Environment Variables**. The Environment Variables window shows two lists, one for user variables and one for system variables.

4. Under the user variables list, click **New**, and type values for the variable name and value. For example, if you put the LK repository in `F:\SAM_dev\lk`, you would set the environment variable's name to "LKDIR" and its value to "F:\SAM_dev\LK" (you do not need to type the quotes).

#### Use a batch file to set the environment variables:

If you build more than one branch of SAM, you can use a batch file to set environment variable values before you build each branch.

For example, for repositories stored in `F:\SAM_dev\my_branch\lk`, `F:\SAM_dev\my_branch\wex`, `F:\SAM_dev\my_branch\ssc`, and `F:\SAM_dev\my_branch\sam`,  you could create a text file in the `F:\SAM_dev` folder named `set_env.bat` containing these lines:

```
REM wxWidgets-3.1.0 installation folder
setx WXMSW3 C:\wxWidgets-3.1.0

REM LK, WEX, SSC and SAM folders
setx LKDIR F:\SAM_dev\my_branch\lk\
setx WEXDIR F:\SAM_dev\my_branch\wex\
setx SSCDIR F:\SAM_dev\my_branch\ssc\
setx SAMNTDIR F:\SAM_dev\my_branch\sam\
```
Then from a Command window, navigate to the `F:\SAM_dev` folder, type `set_env` and press Enter to automatically create the variables and set their values.

### 5. Build the projects

For each of the four projects, use VS 2013 Express to open the solution file (.sln) and build Debug and Release configurations for both 32-bit and 64-bit platforms as you did for wxWidgets. Build the projects in the following order (note that LK and WEX have to be built twice):

1. `.../SAM_dev/lk/build_vc2013/lkvc13wx3.sln` (ignore errors)
2. `.../SAM_dev/wex/build_vc2013/wexvc13wx3.sln` (ignore errors)
3. `.../SAM_dev/lk/build_vc2013/lkvc13wx3.sln`
4. `.../SAM_dev/wex/build_vc2013/wexvc13wx3.sln`
5. `.../SAM_dev/ssc/build_vc2013/ssc_vc2013.sln`
6. `.../SAM_dev/sam/build_vc2013/SAMnt_vc2013.sln`

The build order is important because of dependencies between the projects, and because the SAM build process copies `libcurl` library files from the WEX folder to the SAM folder.

#### Step-by-step instructions for building a project in VS 2013

1. On the **File** menu, click **Open Project** to open the `.sln` file.

2. In the toolbar at the top of the Window, choose **Debug** and **Win32** to build the Debug configuration for the 32-bit platform.

3. On the **Build** menu, click **Build**, or press the F7 key.

4. The console at the bottom of the window will show you the status of the build. When the build finishes, you should see a message like "Build: 2 succeeded, 0 failed, 0 skipped." You can ignore warnings. Errors will prevent the build from succeeding.

5. When the build is complete, repeat Steps 2-4 to build Debug and Release configurations for the Win32 and x64 platforms.

![Screenshot of VS 2013 console](/images/vs_2103_console.png)

[[/images/vs_2103_console.png]]

[[/images/vs_2103_console.png|Screenshot of VS 2013 console]]

### 6. Test the build

After you have built the four projects, test the build by starting SAM and running a simulation.

1. In the SAM folder, go to `build_vc2013/deploy/win32`, and run `sam.exe`.

2. After SAM starts, on SAM's Welcome page, click **Start a new project**.

3. Choose **Photovoltaic (detailed)** and **Residential (distributed)**.

4. Click **Simulate** at the bottom left of the SAM window. SAM should run a simulation and display results.

5. Click **Macros** under the **Simulate** button, click one of the macro names, and click **Run macro** or **View code**. The macro should and you should see the macro code, indicating that LK built correctly.

6. On the Location and Resource page, click **View data**. A DView window should open indicating that the WEX project DView built correctly. (SAM also uses DView to display data on the Results page.)
