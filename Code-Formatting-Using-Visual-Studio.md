In order to make sure SAM's code has a consistent format, we ask contributors to use automatic code formatting. wxWidgets comes with a .editorconfig file that we use within the SAM, SSC, LK, and Wex repositories. In order to set up this file for the SAM project:

1. Copy .editorconfig from wxWidgets to the same folder as your [umbrella CMake file](https://github.com/NREL/SAM/wiki/Windows-Build-Instructions#7-run-cmake-to-generate-sam-vs-2019-project-files)
2. Ensure the ["Follow project coding conventions" ](https://docs.microsoft.com/en-us/visualstudio/ide/create-portable-custom-editor-options?view=vs-2019#troubleshoot-editorconfig-settings) box is checked in Visual Studio
3. Reload the project as needed.

If you are editing an older file and want to bring it up to conventions all at once, use Edit > Advanced > Format Document.
