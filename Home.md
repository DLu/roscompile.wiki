roscompile is a tool that examines ROS (Catkin) packages, analyzes the files within, fixes common errors and tweaks the style. 

# Features
## Dependencies
 * Checks for dependencies by looking in the source code and launch files. 
 * Inserts build and run dependencies into your package.xml

## Python
 * If you have python code, will automatically generate setup.py for you.

## Plugins
 * If you use pluginlib, will search your code for PLUGINLIB_EXPORT_CLASS macros, and update your plugin xml accordingly. 

## People 
 * Reads the &lt;author> and &lt;maintainer> tags
 * Allows you to specify a canonical name and email address to replace all variants on your name 
 * 'dlu', 'Dave Lu', 'David Lu'', 'dlu@TODO' can all become 'David V. Lu!!'