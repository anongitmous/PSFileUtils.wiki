The genesis of the functionality contained within this group of cmdlets arose from a music purchase I had made wherein subsequent to the purchase, I realized that I already had the exact same recording, albeit as part of a collection from the same performer. Thankfully, the vendor refunded me the purchase price, but considering the size of my music collection, that it is spread across various drives and directories, and that I was relying on Windows File Explorer, and that that approach had failed to prevent the problem, I resolved to come up with something more robust in terms of verifying non-duplication prior to making a music purchase.  

As alluded to above, I had been utilizing Windows File Explorer, and that in a variety of ways: visually (i.e. through eyeballing directory contents) or otherwise (i.e. running searches on drives and directories). The former is not very reliable, the latter for me was more often than not brutally slow. Additionally, I found the latter to be inaccurate on multiple occasions (in particular, informing me that something was not to be found on the file system when in fact it was). As to the latter approach, I've tried optimizing it in a variety of ways over the years, but it's always been slow. Hence, if there's a file that I'm very interested in finding, I've resigned myself to executing the search and then leaving it be, sometimes for hours. What I was wanted was something that would work on file and directory names only, support regular expressions, and be fast.  

My first thought was to use [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]] by piping it into a suitable [[where|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/where-object]] clause. I tried it a few times, but it was unwieldy at best. I then considered making a script that I could add to my profile, but that doesn't have the convenience of a cmdlet and so, I decided upon that tack.  








First and foremost, Get-Match is not a replacement for [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]]. It
