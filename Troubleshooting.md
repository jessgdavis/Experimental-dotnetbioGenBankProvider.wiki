# Common Issues
[Back Home](Home)

Note: All screenshots here are taken in Visual Studio, but the same general steps also apply in Xamarin Studio

### The package wont work, with an error like “the package doesn’t work with .NET Framework v x.x.x"

Solution: open up your project options, and ensure that the target framework is .NET Framework v4.5.1/v4.5.2 (or fiddle around until you find a target framework that the package decides to work with):
![Screenshot 2016-08-09 14.37.39.png](https://bitbucket.org/repo/gaaxA5/images/3383326437-Screenshot%202016-08-09%2014.37.39.png)
    
### I’m trying to execute code in F# interactive/ I’m using an F# script file, and the code wont work

Solution: When using F# interactive you have to provide a reference to the library you are using. For example:
![Screenshot 2016-08-09 14.43.01.png](https://bitbucket.org/repo/gaaxA5/images/3002510095-Screenshot%202016-08-09%2014.43.01.png)
   

And you must ensure you execute these lines in F# interactive before trying to execute any code using classes/ methods from the library.
