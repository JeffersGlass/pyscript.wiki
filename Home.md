**Updated 9/9/22**

# Personal PyScript Projects

## Projects
* [The 7 Guis in PyScript](https://jeff.glass/project/the-7-guis-pyscript/)
* [Rich in PyScript](https://jeff.glass/project/richdemo/)
* Live Python Object Viewer - In Progress

## [Blog Posts](https://jeff.glass/tags/python/)
* [Monkeypatching Rich for Beautiful Terminals in Pyscript](https://jeff.glass/post/pyscript-rich/)
* [Passing Objects between PyScript and JavaScript](https://jeff.glass/post/pyscript-js-functions/)
* [SciKit Image Processing](https://jeff.glass/post/scikit-image-processing/)
* [Uploading and Manipulating Images in PyScript](https://jeff.glass/post/pyscript-image-upload/)
* [The 7 Guis PyScript - Explanations and Details](https://jeff.glass/post/7-guis-pyscript/)
* [Intro to PyScript](https://jeff.glass/post/pyscript-intro/)
* Python Dicts look like JavaScript Objects - Reform from twitter thread?
* What's new in PyScript 2022.9?.1 - In Progress
* Concurrency/Asyncio - In Progress
* Why PyScript Can't Find Your Files - In Progress
* File I/O In PyScript - In Progres
* Common Issues for New PyScript Devs - In Progress
* Creating Pyodide Packages - Exploring
* Interactive Module Development Process - Exploring
* The PyScript/Pyodide test process - early sketch


# PyScript Core Projects

## Open PR's
* Coming: PR to upgrade to Codemirror 6 based on  [codemirror-6 branch](https://github.com/JeffersGlass/pyscript/tree/codemirror-6). Also addresses [issue #531](https://github.com/pyscript/pyscript/issues/531)
* [#715 Improve Detection of Scripts that Require Top Level Await](https://github.com/pyscript/pyscript/pull/715)
  * Status: Waiting on Me
  * Todo: 
    * Rebase with new runtime setup (done?)
    * Add tests
    * See if this interacts with any changes to async scripts per [#751](https://github.com/pyscript/pyscript/issues/751)

## Open Issues 
* [Not All Browser Events are Represented in py-on* Events](https://github.com/pyscript/pyscript/issues/801)
* [#519 Add local package loading to \<py-env\>](https://github.com/pyscript/pyscript/issues/519)
* [#502 Allow Users to Override stdin when loading Pyodide](https://github.com/pyscript/pyscript/issues/502)

## Conversations 
* [#769 Behavior of display() targets](https://github.com/pyscript/pyscript/issues/769)
* [#751 async <py-script> tags are blocking the execution flow](https://github.com/pyscript/pyscript/issues/751)
* [#712 No Python output if console.log() is called after Python code](https://github.com/pyscript/pyscript/issues/712)
* [#546 PyScript should include version information](https://github.com/pyscript/pyscript/issues/546)

## Interesting Issues
* [#756 Add docs for opening/saving files](https://github.com/pyscript/pyscript/issues/756)

## Closed PR's/Issues
* [#753 Docs: How To Pass Objects between JavaScript and PyScript](https://github.com/pyscript/pyscript/pull/753)
  * Status: Merged
* [#714 Top-Level-Await Code Detection Misses Some Cases](https://github.com/pyscript/pyscript/issues/714)
  * Status: Closed (fixed by using runPythonAsync for all scripts)
* [#686 Execute pys-on* events when triggered, not at load](https://github.com/pyscript/pyscript/pull/686)
  * Status: Merged
* [#685 event handler code is being executed at load time](https://github.com/pyscript/pyscript/issues/685) Issue solved by #686
* [PR #503 Namespaces Support ](https://github.com/pyscript/pyscript/pull/503)
  * Status: Closed without Merging
  * Notes: After much excellent discussion, closed in favor of waiting on the runtime overhaul happening mid 2022, which will involve rethinking namespaces anyway
* [PR #311 Provide Visible Error if <py-env> paths is used in a local HTML file](https://github.com/pyscript/pyscript/pull/311)
  * Status: Merged

# About Me
Certified [Honey Badger](https://community.anaconda.cloud/t/and-the-august-2022-honey-badgers-are-drumroll-please/35217)

![honeybadger_small](https://user-images.githubusercontent.com/1931111/189414236-5e9e8e82-592c-4a18-abb9-e3638e3afbe0.jpg)
