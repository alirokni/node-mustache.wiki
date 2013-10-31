## rokni-net; node.js and mustache
***
This is a repository of server side templating with node.js and mustache

The file structure is as follows:
<ol>
  <li>release	    // directory which holds all assets and templates after minifying and/or concatenation and/or optimization, running grunt will make a clean copy of this directory</li>
  <li>build         // source files</li>
  <li>app.js	    // controller which starts a server on http://127.0.0.1:1337/</li>
  <li>Gruntfile.js  // to setup and run grunt.js read <a href="http://stackoverflow.com/a/15712530" target="_blank>answer to the question</a></li>
  <li>node_modules  // all modules related to the project - npm install (with no args in a package dir)
    <br/>Modules:
    <ul>
      <li>grunt</li>
      <li>grunt-contrib-clean</li>
      <li>grunt-contrib-imagemin</li>
      <li>grunt-contrib-concat</li>
      <li>grunt-contrib-copy</li>
      <li>grunt-contrib-jshint</li>
      <li>grunt-contrib-less</li>
      <li>grunt-contrib-uglify</li>
      <li>grunt-contrib-watch</li>
      <li>mustache</li>
    </ul>
  </li>
  <li>package.json  // Project's metadata which is stored by npm, for more information visit <a href="http://package.json.nodejitsu.com/" target="_blank>package.json</a>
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
</ol>

