# General description

Physics is done using Matter.js. It suits well because it separates logic and state. Objects are mostly plain data structures which are passed to _pure_ library functions. 

There is a problem with cyclic dependencies when trying to serialise bodies, it can be solved by writing custom Serializer implementation.