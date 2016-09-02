# PyNSXv #
## A python toolbox for NSX for vSphere 

PyNSXv is a high level python based library that exposes ready to use work-flows and a CLI tool that can be used to control VMware NSX for vSphere

PyNSXv can be used in two different ways, as a library by importing the files in the /library subdirectory into your code, or as a CLI tool by executing pynsxvon the command line after installation. To install PyNSXv you can use PIP on your system

PyNSXv is still a work in progress, and it is unlikely that it will ever expose 100% of the NSX API.  Feature requests are welcome via the issues tracker on the projects github page.

Currently PyNSXv functionality covers the following key areas:

* Logical Switching
* Logical Routing
* NSX Edge Gateway
* NSX Edge Load Balancer

## Is PyNSXv supported?

This module is opensource, and as such is _not supported_ by VMware, and comes with no warranties express or implied.  Please test and validate its functionality before using in a production environment.

Whist every endeavour is made to test functionality it is recommended that tools and scripts created with PowerNSX be validated and tested before using in production.

## Contribution guidelines 

Contribution and feature requests are more than welcome, please use the following methods:

  * For bugs and [issues](https://github.com/vmware/pynsxv/issues), please use the [issues](https://github.com/vmware/pynsxv/issues) register with details of the problem.
  * For Feature Requests, please use the [issues](https://github.com/vmware/pynsxv/issues) register with details of what's required.
  * For code contribution (bug fixes, or feature request), please fork the PowerNSX repository, create a feature branch and make your changes, and then submit a pull request.


## How to use PyNSXv?

* [Installation of PyNSXv] (https://github.com/vmware/pynsxv/blob/master/docs/Install%20pynsxv-v1.0.pdf)
* [Using PyNSXv - CLI and Scripts] (https://github.com/vmware/pynsxv/blob/master/docs/PyNSXv-examples%20(CLI%20%2B%20Scripts)-v1.0.pdf)


## License 

Licensed under the X11 (MIT)license (the “License”) set forth below; you may not use this file except in compliance with the License. 

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an “AS IS” BASIS, without warranties or conditions of any kind, EITHER EXPRESS OR IMPLIED. See the License for the specific language governing permissions and limitations under the License.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
