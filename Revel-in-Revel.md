Revel is Revel

is a bit of dog food, even want to call a puppy..

What will the puppy do ?

Well hopefully it will be an integrated system, but mainly to give into to developers, the manual current release et all..

But first lets look at the problems..
and on many major projects, eg smarty, flightgear, 
and believe we I can understand some problems with the manual and documentation outta sync..
doxygen is ok, sphinx sucks, pydoc sucks, jekyll sucks. .all of them suck.. imho


Problems
------------

The source code is constantly changing, and has a release cycle..
Creating a new release means updating master, tagging with version
and set new develop head. 
This changes all the documentation on godoc.org and others as its outta sync.. eg fetures added

The documentation is in a seperate repos, which noones watching and has mistakes, is outta sync and is nto updated..
it contains date which is outta date for 'develop' and user on master is trying a feature that not exists..

Solution
--------------------

The stage we need to be at, is that we dont need third party apps to make revel docs and website..
instead we use revel itself to create its own documentation, and an application.
This application can run background jobs, and integrate with github and alike..

Im not sure what the complete solution is.. but.. an application would be helpful.. eg

landing page.. and latest release, and date etc
/home

/about - page with project info, eg newgrioups, developers, structure simply explaines, issues et all

/manual/:VERSION/en - the english version of the manual


Code Docs
=======================

We need to research sticking the docs and the code together.. in some places..

Documentation of core code and libs and modules et all need to run in concert.

Take for example.. a new module.. eg revel/modules/faker
The module would need the revel structure and contain
- a version.yaml file and the vars also
-  a commented conf/routes file
- a README.md with the basic description and simple usage
- the app/*.go files and namespace
- a doc.go file to make it work on godoc.go
- a docs/directory with derailed info
- a _skel/ directory for all crap

Particular with modules.. we can in some small enforce a simple obvious structure to accomodate both..
even third part stuff..


to finishe when i get home


  


