The genesis of the functionality contained within this group of cmdlets arose from a music purchase I had made wherein subsequent to the purchase, I realized that I already had the exact same recording, albeit as part of a collection from the same performer. Thankfully, the vendor refunded me the purchase price, but considering the size of my music collection, that it is spread across various drives and directories, and that I was relying on Windows File Explorer, and that that approach had failed to prevent the problem, I resolved to come up with something more robust in terms of verifying non-duplication prior to making a music purchase.  

As alluded to above, I had been utilizing Windows File Explorer, and that in a variety of ways: visually (i.e. through eyeballing directory contents) or otherwise (i.e. running searches on drives and directories). The former is not very reliable, the latter for me was more often than not brutally slow. Additionally, I found the latter to be inaccurate on multiple occasions (in particular, informing me that something was not to be found on the file system when in fact it was). As to the latter approach, I've tried optimizing it in a variety of ways over the years, but it's always been slow. Hence, if there's a file that I'm very interested in finding, I've resigned myself to executing the search and then leaving it be, sometimes for hours. What I was wanted was something that would work on file and directory names only, support regular expressions, and be fast.  

My first thought was to use [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]] by piping it into a suitable [[where|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/where-object]] clause. I tried it a few times, but it was unwieldy at best. I then considered making a script that I could add to my profile, but that doesn't have the convenience of a cmdlet and so, I decided upon that tack.  

While I did my best to ensure that anyone familiar with [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]] would be able to use its [[Get–Match]] analog in these utilities, it is not a replacement for [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]]. The biggest difference is that [[Get–Match]] is designed to work exclusively with the FileSystem provider, whereas [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]] can be used with a variety of [[providers|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_providers]]. Additionally, there are certain aspects of [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]] which have not been surfaced: of course, those which are not supported by the FileSystem provider have not been surfaced, others, such as Exclude/Include have not been surfaced because considering that [[Get–Match]] supports regular expressions, I determined that they were neither necessary nor helpful, and some, such as [[Filter|Why-is-‐Filter-Not-Surfaced?]] have been excluded because they didn't meet the necessary objectives for [[Get–Match]].  

The initial objectives were:
* regular expression support
* support for finding matching files and directories
* support for finding only matching files
* support for finding only matching directories
* support for specifying separate matching criteria for both directories and files so that only when both match will it be considered an overall match
* support for bridging contexts: matches can span directory segments and file names
* recursive search enabled by default
* support for all applicable parameters offered by [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]]

Later, upon extended use of [[Get–Match]], the following objectives were added:
* given `n` search terms, automatically create a regex comprised of all permutations of those terms
  * e.g. if the search terms `beethoven,sonata` were given, the regular expression `(?:beethoven.*sonata)|(?:sonata.*beethoven)` will be generated
  * e.g. if the search terms `mozart,symph,hogwood` were given, the regular expression `(?:mozart.*symph.*hogwood)|(?:symph.*mozart.*hogwood)|(?:hogwood.*mozart.*symph)|(?:mozart.*hogwood.*symph)|(?:symph.*hogwood.*mozart)|(?:hogwood.*symph.*mozart)` will be generated
* skip (suppress the output of) empty directories by default
* the ability to replace user-specified strings with configurable variants in the regular expression
  * e.g. if the user wanted to have `o` matched by it and any of the following accented variants `ó, ò, ö, õ`, within the search term `'Jeno Jando'`, then the regular expression `'jen[oóòöõ] jand[oóòöõ]'` will be generated and all of the following would be matched  
    Jenő Jandó  
    Jeno Jandó  
    Jenő Jando  
    Jeno Jando  
* the ability to save all possible configurations in a configuration file, with each 'canned' query given a unique name that can be referenced as an argument to [[Get–Match]]
* the ability to override any canned arguments via a command line override


