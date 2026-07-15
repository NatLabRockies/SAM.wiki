SAM consists of several software packages described in the [SAM readme](https://github.com/NREL/SAM/blob/develop/README.md). 

Its dependencies are:

- C++ standard libraries
- wxWidgets
- googletest
- CMake
- OR-Tools
- jsoncpp

If you are building a full desktop version of SAM, after setting up your C++ development environment and building wxWidgets 3.2.8.1, you should always build the packages in the following order to meet the dependency requirements:

1. LK
2. WEX
3. SSC
4. SAM

The WEX and SSC builds each include special standalone applications:

- WEX: DView, LKscript.

- SSC: SDKtool, TCSconsole, which include the LKscript. TCSconsole also includes DView.

<table>
<tr><th>Package</th><th>Dependencies</th></tr>
<tr><td>LK</td><td>wxWidgets</td></tr>
<tr><td>WEX</td><td>wxWidgets, LK, jsoncpp</td></tr>
<tr><td>SSC</td><td>LK, WEX&#42, or-tools;</td></tr>
<tr><td>SAM</td><td>wxWidgets, LK, WEX, SSC</td></tr>
</table>