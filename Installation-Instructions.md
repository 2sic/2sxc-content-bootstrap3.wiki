## Prerequisites: DNN and 2sxc
This may be a bit basic but of course you need to

1. Install [DNN](http://www.dnnsoftware.com/community/download)
2. Install [2sxc](http://sexycontent.codeplex.com/releases) in DNN (go to _Host_ > _Extensions_ > _Install..._)

## Automatic Installation
Whenever you install 2sxc on a DNN portal, or when you create a new portal on a DNN with 2sxc installed, 2sxc will automatically ask you if you want to install this. So the standard procedure is:

1. Add a _Content_ module to the page
1. you should now see a dialog asking you to install standard templates, now click on the install button   
note: if different templates are offered, take the bootstrap3  
note: if you already customized some content on a 2sxc-portal, you can still late-install these, check the manual installation steps further below.

## Manual Installation of Everything
If ever you started by customizing _2sxc Content_ then the auto-install won't appear any more. You can still import this package manually, like this:

1. First, download the latest [package](https://github.com/2sic/2sxc-content-bootstrap3/releases) 
1. On a _Content_ module, go to the 2sxc _Administration_ (2sxc-toolbar with gear-icon, or dnn-pencil-button > Admin)
1. There, go to the tab _App_
1. In that tab, click on "Import parts" - which imports a package _into_ the existing package
1. Now select the package you downloaded before, and install