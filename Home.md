**Updated 9/9/22**

- [Personal PyScript Projects](#personal-pyscript-projects)
  * [Projects](#projects)
  * [Blog Posts](#blog-posts)
- [PyScript Core Projects](#pyscript-core-projects)
  * [Open PR's](#open-pr-s)
  * [Open Issues](#open-issues)
  * [Conversations](#conversations)
  * [Interesting Issues](#interesting-issues)
  * [Closed PR's/Issues](#closed-pr-s-issues)
- [About Me](#about-me)

# Personal PyScript Projects

## Projects
* [The 7 Guis in PyScript](https://jeff.glass/project/the-7-guis-pyscript/)
* Rich in PyScript - In Progress
* Live Python Object Viewer - In Progress

## [Blog Posts](https://jeff.glass/tags/python/)
* [Passing Objects between PyScript and JavaScript](https://jeff.glass/post/pyscript-js-functions/)
* [SciKit Image Processing](https://jeff.glass/post/scikit-image-processing/)
* [Uploading and Manipulating Images in PyScript](https://jeff.glass/post/pyscript-image-upload/)
* [The 7 Guis PyScript - Explanations and Details](https://jeff.glass/post/7-guis-pyscript/)
* [Intro to PyScript](https://jeff.glass/post/pyscript-intro/)
* What's new in PyScript 2022.9?.1 - In Progress
* Rich in PyScript - In Progress
* Concurrency/Asyncio - In Progress
* Why PyScript Can't Find Your Files - In Progress
* File I/O In PyScript - In Progres
* Common Issues for New PyScript Devs - In Progress
* Creating Pyodide Packages - Exploring
* Interactive Module Development Process - Exploring
* The PyScript/Pyodide test process - early sketch


# PyScript Core Projects

## Open PR's
* [#753 Docs: How To Pass Objects between JavaScript and PyScript](https://github.com/pyscript/pyscript/pull/753)
  * Status: Ready to Merge
* [#715 Improve Detection of Scripts that Require Top Level Await](https://github.com/pyscript/pyscript/pull/715)
  * Status: Waiting on Me
  * Todo: 
    * Rebase with new runtime setup (done?)
    * Add tests
    * See if this interacts with any changes to async scripts per [#751](https://github.com/pyscript/pyscript/issues/751)
* [#686 Execute pys-on* events when triggered, not at load](https://github.com/pyscript/pyscript/pull/686)
  * Status: Waiting on Me
  * Todo:
    * Figure out why `todo` test is failing
    * Figure out why `freedom` (toga) example is failing even with pys-on event behavior restored

## Open Issues 
* [#714 Top-Level-Await Code Detection Misses Some Cases](https://github.com/pyscript/pyscript/issues/714) Issue attempting to be solved by #715 above
* [#685 event handler code is being executed at load time](https://github.com/pyscript/pyscript/issues/685) Issue attempting to be solved by #685 above
* [#519 Add local package loading to \<py-env\>](https://github.com/pyscript/pyscript/issues/519)
* [#502 Allow Users to Override stdin when loading Pyodide](https://github.com/pyscript/pyscript/issues/502)

## Conversations 
* [#751 async <py-script> tags are blocking the execution flow](https://github.com/pyscript/pyscript/issues/751)
* [#712 No Python output if console.log() is called after Python code](https://github.com/pyscript/pyscript/issues/712)
* [#546 PyScript should include version information](https://github.com/pyscript/pyscript/issues/546)

## Interesting Issues
* [#756 Add docs for opening/saving files](https://github.com/pyscript/pyscript/issues/756)

## Closed PR's/Issues
* [PR #503 Namespaces Support ](https://github.com/pyscript/pyscript/pull/503)
  * Status: Closed without Merging
  * Notes: After much excellent discussion, closed in favor of waiting on the runtime overhaul happening mid 2022, which will involve rethinking namespaces anyway
* [PR #311 Provide Visible Error if <py-env> paths is used in a local HTML file](https://github.com/pyscript/pyscript/pull/311)
  * Status: Merged

# About Me
Certified [Honey Badger](https://community.anaconda.cloud/t/and-the-august-2022-honey-badgers-are-drumroll-please/35217)

![honeybadger_small](https://user-images.githubusercontent.com/1931111/189414236-5e9e8e82-592c-4a18-abb9-e3638e3afbe0.jpg)
