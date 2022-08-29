# Welcome to the MuesliNext wiki!

In this documentation we describe the main highlights for further development of WebAppGenerator. With WebAppGenerator the user can create his own website without any programming knowledge, which contains different types of Widgets and can be connected to databases.

The "Intutable" project (https://gitlab.com/intutable/intutable.gitlab.io and https://intutable.gitlab.io/) is used to create the back-end where the database is stored. The path for the back-end code is the following: _src/backend_. For more information about configuring the intutable-plugins, see https://github.com/pvs-hd-tea/MuesliNext/wiki/Intutable-and-SWR.

The generation of the pages is possible with the React framework and the open source WYSIWYG content editor Editor.js. The code is located under _src/components/internal_ and can be customized according to your own requirements. So far, the information about the generated pages is stored in a json file and this could be exported, or imported. More about this in _src/components/internal/General.tsx_.

The _src/components/widgets_ path contains all static and dynamic widgets that we have implemented. These are widgets that have not yet been implemented by Editor.js or those that should be customized to meet our requirements. The code structure of the widgets we implemented follows the structure of the editorjs-plugins (read more in https://github.com/pvs-hd-tea/MuesliNext/wiki/EdtorJS).

Helper functions for fetching the data, json parsing, etc. could be found in _src/data_.

Our repository can be cloned via: 
* **git clone git@github.com:pvs-hd-tea/MuesliNext.git**

or via:

* **git clone https://github.com/pvs-hd-tea/MuesliNext.git**. 

Then all dependencies can be installed via: 

* **npm install** 

and the app can be run with 

* **npm run dev**.

All code is checked by EsLint, so commits are only possible when the code is e.g. linted and correctly formatted (automatic formatting of the code is possible with **npm run** format).


![WebAppScheme](https://github.com/pvs-hd-tea/MuesliNext/blob/develop/static/WebAppScheme.png)
