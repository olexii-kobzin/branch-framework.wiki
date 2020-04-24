## Reflection speed issue
As it turned out reflection is slow. Slow enough for high performance microframework. It takes 2ms out of total 45ms request for each `ReflectionClass` instantination on my Vagrant. Not mentioning `ReflectionFunction` and `ReflectionMethod`\
My next plan after polishing enough other parts of the framework: change container to not use reflection, or at least use it optionally. And to think on clever purely PHP request caching if possible


