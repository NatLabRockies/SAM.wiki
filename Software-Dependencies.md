SAM consists of several software packages described in the [SAM readme](https://github.com/NREL/SAM/blob/develop/README.md). 

Its dependencies are:

- C++ standard libraries
- wxWidgets 3.1.1
- googletest
- CMake

If you are building a full desktop version of SAM, after setting up your C++ development environment and building wxWidgets 3.1.0, you should always build the packages in the following order to meet the dependency requirements:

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
<tr><td>WEX</td><td>wxWidgets, LK</td></tr>
<tr><td>SSC</td><td>LK, WEX&#42;</td></tr>
<tr><td>SAM</td><td>wxWidgets, LK, WEX, SSC</td></tr>
</table>

\*For SSC, if you remove SDKtool and TCSconsole from your project, then SSC only requires the standard C++ libraries.