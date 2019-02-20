# Dependencies
This app uses the following packages
* [NodeJs](https://nodejs.or)<br />`$ sudo apt-get install nodejs npm`
* [Bower](https://bower.io/)<br />`$ npm install -g bower`
* [Grunt](https://gruntjs.com/)<br />`$ npm install -g grunt grunt-cli`

# Install
Go in the target directory and clone the interface by run this command:
```
$ git clone -b new_interface https://github.com/bioversity/Crop-Ontology.git .
```
Then update dependent packages:
```
$ npm update && bower update
```
Done.

# Edit
The new interface is built with Ecmascript 6 and Sass (scss).<br />
As you can see in the [index.html](https://github.com/bioversity/Crop-Ontology/blob/new_interface/index.html) file, the system load a minified css and javascript files, so when you edit some Es6 or sass file, it must to be compiled in a browsers compatible version.<br />
The Grunt task runner will do the compilation on each saving:
```
$ grunt watch
```
Output:<br />
![grunt_output](https://user-images.githubusercontent.com/746559/53120158-7ef32d80-3551-11e9-9a8b-d07035419b6a.png)

Now you can do your edits and save.