## rokni-net; node.js and mustache
***
This is a repository of server side templating with node.js and mustache

The file structure is as follows:
<ul>
  <li>build	    // files after minification and/or concatnation and/or optimizatoin</li>
  <li>source        // source files</li>
  <li>app.js	    // controler</li>
  <li>Gruntfile.js  //</li>
  <li>node_modules  // all modules related to the project - `npm install (with no args in a package dir)`
    <br/>Modules:
    <ul>
      <li>grunt-contrib-clean</li>
      <li>grunt-contrib-concat</li>
      <li>grunt-contrib-copy</li>
      <li>grunt-contrib-jshint</li>
      <li>grunt-contrib-less</li>
      <li>grunt-contrib-uglify</li>
      <li>grunt-contrib-watch</li>
      <li>grunt</li>
    </ul>
  </li>
  <li>package.json  // Project's metadata which is stored by npm, for more information visit [package.json](http://package.json.nodejitsu.com/)  
    <br/>devDependencies:<br/>
    <ul>
      <li>grunt</li> 
      <li>grunt-contrib-concat</li>
      <li>grunt-contrib-jshint</li>
      <li>grunt-contrib-less</li>
      <li>grunt-contrib-uglify</li>
      <li>grunt-contrib-watch</li>
      <li>grunt-contrib-imagemin</li>
      <li>grunt-contrib-clean</li>
      <li>grunt-contrib-copy</li>
    </ul>
  </li>
</ul>