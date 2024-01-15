The genesis of the functionality contained within this group of cmdlets arose from a music purchase I had made wherein subsequent to the purchase, I realized that I already had the exact same recording, albeit as part of a collection from the same performer. Thankfully, the vendor refunded me the purchase price, but considering the size of my music collection, that it is spread across various drives and directories, and that I was relying on Windows File Explorer visually (i.e. through eyeballing directory contents) or otherwise (i.e. running searches on drives and directories), I resolved to come up with something more robust in terms of verifying non-duplication prior to making a purchase.  

I had first utilized the search functionality within Windows File Explorer, but that was brutally slow. I've tried optimizing that path in a variety of ways over the years, but it's always been slow. It's one of those things that if I'm really interested in finding something irrespective of whether it is a file name, directory name, or something potentially in the content of a file, I will execute the search and then leave it be, sometimes for hours. What I was looking for was something that would work on file and directory names only, support regular expressions, and be fast.  

My first thought was to use [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem].  

[[PodConditions|https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions]]  





First and foremost, Get-Match is not a replacement for [[Get-ChildItem|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem]. It
