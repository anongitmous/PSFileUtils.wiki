Why wasn't the [[-Filter|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem#-filter]] parameter of [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]] surfaced in the [[Get-Match]] cmdlet?  

Initially, I wanted to have this parameter surfaced and had done so initially because whenever one can hand off work to a provider (especially one as highly-optimized as a file system provider), it is typically better to do so. However, through experience in using it along with a variety of experiments run on Powershell 7.3.10 Core, I determined that it did not achieve what I needed. Consider:  

Calling `Get-ChildItem`, which directories and files does it match if our current directory is the parent of the directory `Testing` using the following filter?  

`-Filter '*foo*bar*'`  

* Will it match a directory with the path '.\Testing\FooBar\'?
  * Yes
  * Match is on the leaf directory segment
* Will it match a directory with the path '.\Testing\FooBar\SubDirectory\'?
  * No
  * Non-leaf directory segments are not matched
* Will it match a file with the path '.\Testing\FooBar\SubDirectory\New Text Document.txt'?
  * No
  * Files are not matched even though a directory segment does match
* Will it match a directory with the path '.\Testing\FooOrBar\'?
  * Yes
  * Match is on the leaf directory segment
  * The '*' wild card works properly
* Will it match a directory with the path '.\Testing\FooOrBar\SubDirectory\'?
  * No
  * Non-leaf directory segments are not matched
* Will it match a file with the path '.\Testing\FooOrBar\SubDirectory\FooSomethingBar.txt'?
  * Yes
  * Leaf file elements at arbitrary descendant depth can be matched
  * Because we know that non-leaf directory segments are not matched (per the above), we can conclude that the match is on the leaf element again, which in this case is a file name.
  * The '*' wild card works properly
* Will it match a directory with the path '.\Testing\Foo\Intermediate\Bar\'?
  * No
  * Directory segment bridging searches with a leaf segment that should match do not work
* Will it match a directory with the path '.\Testing\Foo\Intermediate\Bar\SubDirectory\'?
  * No
  * Directory segment bridging searches do not work
* Will it match a file with the path      '.\Testing\FooBar.txt'?
  * Yes
  * Leaf file elements of an immediate descendant can be matched
  * The '*' wild card works properly
* Will it match a file with the path      '.\Testing\FooSomethingBar.txt'?
  * Yes
  * Match is on the leaf file element
  * The '*' wild card works properly
* Will it match a file with the path      '.\Testing\Foo\Bar.txt'?
  * No
  * Directory segment to file leaf bridging searches that should match do not work
* Will it match a file with the path      '.\Testing\Foo\Barum.txt'?
  * No
  * Directory segment to file leaf bridging searches that should match do not work
* Will it match a file with the path      '.\Testing\Foo\Intermediate\Bar.txt'?
  * No
  * Directory segment to file leaf bridging with intermediate directory searches that should match do not work
* Will it match a file with the path      '.\Testing\Foo\Intermediate\Bar\SubDirectory\Some.txt'?
  * No
  * Because (per the above) we know that non-leaf directory segments are not matched, it is consistent that a file that does not match the pattern would not be returned in such a scenario even though its path should match

Hence, it appears that the [[-Filter|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem#-filter]] parameter of [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]] parameter is pretty limited in its utility.  

The specified pattern only matches on either the file name or directory segment.  

It does not bridge directory segments, nor will it bridge directory to file name.  

Hence, it looks as though [[-Filter|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem#-filter]] matches only on leaf elements:
* In the case of directories, the last segment
* In the case of files, the file name

Per all of the above, I decided not to surface the [[-Filter|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem#-filter]] parameter of [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]].

A sample directory and file structure which can be used to validate the above can be downloaded [here](https://github.com/anongitmous/PSFileUtils/files/13944029/Testing.zip).  
  