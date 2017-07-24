# SAM Build Instructions for Windows

### 1. Install Visual Studio Express 2013

These instructions are for building SAM with Microsoft Visual Studio 2013 Express for Windows Desktop with Update 5 (VS 2013 Express), which is an older version of Microsoft's free integrated development environment (IDE). Using this version of Visual Studio will ensure that all of SAM's components build correctly.

If you have a different version of Visual Studio installed on your computer, you can install and run VS 2013 Express side-by-side with the other version.

If you do not have VS 2013 Express installed on your computer, you can download it from the list of older versions at [[https://www.visualstudio.com/downloads/]]. Scroll to the bottom of the page and follow the link to older versions. The download requires a free Microsoft account with Visual Studio Dev Essentials. 

### 2. Build wxWidgets 3.1.0

SAM's user interface uses wxWidgets 3.1.0. You will need to download Windows source code for version from [[https://www.wxwidgets.org/downloads/]].

1. Start VS 2013 Express.

2. Open the `build/msw/wx_vc12.sln` Visual Studio Solution file in the folder where you extracted the wxWidgets 3.1.0 flies. There are project files for other versions of Visual Studio, so be sure to open the `vc12` file

3. Build Debug and Release configurations for both 32-bit and 64-bit platforms: In the VS 2013 Express toolbar, choose the configuration and platform, and then either press the F7 key, or choose **Build Solutino** from the BUILD menu.

If the builds succeed, you should see the following folders in the `wxWidgets-3.1.0/build/msw` folder:

```
vc_mswu
vc_mswud
vc_x64_mswu
vc_x64_mswud
```

### 3. Clone or Download the Code Repositories

If you plan to contribute code to the repositories, use Github to clone the repositories to your computer. If you want to build your own versions of the software without contributing code, or just want to examine the source code, you can download zip files of the repositories and extract them instead of cloning them.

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

Environment variables store values that programs and processes on your computer can use. SAM's build tools use five environment variables to determine where the files it needs are stored on your computer. Before building the projects, you should set the following environment variables to point to each of the four folders you created to store the repositories.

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

4. Under the user variables list, click **New**, and type values for the variable name and value. For example, if you put the LK repository in `F:\SAM_dev\lk`, you would set the environment variable's name to "LKDIR" and its value to "F:\SAM_dev\LK" (you do not need to type quotes).

#### Use a batch file to set the environment variables:

If you build more than one branch of SAM, you can use a batch file to set environment variable values before you build each branch.

For example, for repositories stored in `f:/SAM_dev/my_branch/SAM`, `f:/SAM_dev/my_branch/lk`, `F:/SAM_dev/my_branch/wex`, and `f:/SAM_dev/my_branch/ssc`, you could create a text file in the `f:/SAM_dev` folder named `set_env.bat` containing these lines:

```
REM wxWidgets-3.1.0 installation folder
setx WXMSW3 C:\wxWidgets-3.1.0

REM LK, WEX, SSC and SAM folders
setx LKDIR F:\SAMdev\my_branch\lk\
setx WEXDIR F:\SAMdev\my_branch\wex\
setx SSCDIR F:\SAMdev\my_branch\ssc\
setx SAMNTDIR F:\SAMdev\my_branch\SAM\
```
Then from a Command window, go to the `F:/SAM_dev` folder, type `set_env` and press Enter to automatically create the variables and set their values..

### 5. Build the projects

For each of the four projects, use VS 2013 Express to open the solution file (.sln) and build Debug and Release configurations for both 32-bit and 64-bit platforms as you did for wxWidgets. Build the projects in the following order (note that LK and WEX have to be built twice):

1. `.../SAM_dev/lk/build_vc2013/lkvc13wx3.sln` (ignore errors)
2. `.../SAM_dev/wex/build_vc2013/wexvc13wx3.sln` (ignore errors)
3. `.../SAM_dev/lk/build_vc2013/lkvc13wx3.sln`
4. `.../SAM_dev/wex/build_vc2013/wexvc13wx3.sln`
5. `.../SAM_dev/ssc/build_vc2013/ssc_vc2013.sln`
6. `.../SAM_dev/sam/build_vc2013/SAMnt_vc2013.sln`

The build order is important because of dependencies between the projects, and because the SAM build process copies `libcurl` library files from the WEX folder to the SAM folder.

### 6. Test the build

After you have build the four projects, test the build by starting SAM and running a simulation.

1. In the SAM folder, go to `build_vc2013/deploy/win32`, and run `sam.exe`.

2. After SAM starts, on SAM's Welcome page, click **Start a new project**.

3. Choose **Photovoltaic (detailed)** and **Residential (distributed)**.

4. Click **Simulate** at the bottom left of the SAM window. SAM should run a simulation and display results.

5. Click **Macros** under the **Simulate** button, click one of the macro names, and click **Run macro** or **View code**. The macro should and you should see the macro code, indicating that LK built correctly.

6. On the Location and Resource page, click **View data**. A DView window should open indicating that the WEX project DView built correctly. (SAM also uses DView to display data on the Results page.)

### TO DELETE: Nick's quick steps

1. Download and install [wxWidgets](https://github.com/wxWidgets/wxWidgets/releases/download/v3.1.0/wxMSW-3.1.0-Setup.exe)
2. Using GitHub desktop or Git bash, clone the [SAM repo](https://github.com/NREL/SAM-private)
3. Edit set_env.bat for your local directory structure
4. Open build_vc2013\SAM.sln in Microsoft Visual Studio Express 2013
5. Build, test, modify  
6. sam.exe will be placed in SAMnt/deploy/<platform (x64 or Win32)/

These Windows build instructions are based on Microsoft Visual Studio 2013 Express, but should also work with the Professional version of Visual Studio 2013.

### TO DELETE: Original instructions from Aron 

These need to be tested and re-written, possibly for the latest versions of VS Community.

1. Download Visual Studio Express 2013 for Windows Desktop from [[http://www.visualstudio.com/en-US/products/visual-studio-express-vs]]. Usually it is more reliable to download the .iso disk image, and then use a utility like WinCDEmu to mount the .iso image to a virtual drive.  You can download WinCDEmu from [[http://wincdemu.sysprogs.org/]] 
2.	Install VS 2013.  Run VS 2013 and select Help->About->Product license information. Sign in or create a Microsoft.com account to obtain a free license. 
3.	Download wxWidgets 3.1.0 (wxWidgets-3.1.0.zip) from [[https://github.com/wxWidgets/wxWidgets/releases/download/v3.1.0/wxWidgets-3.1.0.zip]]  
4.	Extract to `c:\wxWidgets-3.1.0`
5.	Start VS 2013, and open `c:\wxWidgets-3.1.0\build\msw\wx_vc12.sln`
6.	Build Debug and Release configurations for both Win32 and x64 platforms.  I think it’s easier just to select the build from the tool bar and click ‘Build’ (repeat for 4 configurations) rather than using the Batch Build feature because of all the subprojects in wxWidgets.
7.	Setup the WXMSW3 environment variable to point to `c:\wxWidgets-3.1.0` (Control Panel->System->Advanced system settings->Environment variables).  Also, delete your old WXMSW3x64 environment variable if you have it – it’s no longer needed.
8.	Check out the LK script engine from [[https://github.com/NREL/lk]]. There’s a folder called vc2013_wx3 with VS 2013 project files.  Build the Debug/Release configurations for both win32 and x64.  If successful, the libraries `lkvc13wx3.lib`, `lkvc13wx3d.lib`, `lkvc13wx3x64.lib`, and `lkvc13wx3x64d.lib` will be created in the `lk` folder.  Create a new environment variable called LKDIR that points to your local LK folder.
9.	Check out the wxWidgets Extensions (wex) library from [[https://github.com/NREL/wex]]. There’s a folder called `vc2013_wx3` with VS 2013 project files.  Build the Debug/Release configurations for both win32 and x64.  If successful, the libraries `wexvc13wx3.lib`, `wexvc13wx3d.lib`, `wexvc13wx3x64.lib`, and `wexvc13wx3x64d.lib` will be created in the `wex` folder, and` dview{x64}.exe` and `sandbox{x64}.exe` will exist in the project solution folder.  Both of the executables should run fine.  Create a new environment variable called WEXDIR that points to your local WEX folder.
10.	 Check out the SSC from [[https://github.com/NREL/ssc]].  Use the `build_vc2013\ssc_vc2013.sln` project file and build Debug/Release for both win32/x64.  After compiling, the project file automatically copies the Release `ssc.dll` to the `SAMNTDIR/deploy/win3` or `x64` folder, so that SAM always is using the latest simulation engine library. Create a new environment variable SSCDIR that points to the local SSC folder.
11.	  Check out SAMnt from [[https://github.com/NREL/SAM-private]]. Before compiling, create a new environment variable SAMNTDIR that points to the local SAMnt folder.

Open the `SAMNTDIR/vc2013_wx3/SAMnt_vc2013.sln` project file, and build both Debug/Release and win32/x64.  The `sam.exe` binaries should appear in `SAMNTDIR/deploy/win32/` and `SAMNTDIR/deploy/x64`. 
12.	  To get around the authentication process (which will otherwise occur every time you rebuild SAM), you must modify the registry.  
a.	Click on the Windows button in the bottom left of the desktop.  In the white search bar, type: `regedit`
b.	Open the folder `HKEY_CURRENT_USER -> Software -> NREL -> SAMnt`
c.	In the right side of the registry editor, right click and select New->String-Value
d.	Name the new string: `developer-registration`
e.	Right click on the new string and click “Modify”.  Enter 09332s into the box.

SAM should now run properly!

Note: The WEX SVN contains precompiled binaries for libcurl which SAM uses to access the internet.  SAM should automatically copy `WEX\build_vc2013\libcurl_ssl_win32\bin` to `SAMNTDIR\deploy\win32`, and similarly for the `x64` folders.  

