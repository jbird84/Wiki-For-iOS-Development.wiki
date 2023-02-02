Swift gives us many access control levels to choose from.  

The default Access Control in Swift is Internal Access.

# 5 Access Controls in Swift

* _Open Access_  
-The most unrestricted access control and other developers can subclass it and override those open properties.

* _Public Access_  
-Class can be accessed across different modules (app module and 3rd party library) but cannot be subclassed and its content cannot be overridden.

* _Internal Access_  
-Entities with this access level can be accessed by any files within the same module freely but not outside of it.

* _File-private access_  
-Entities with this access level can only be accessed within the defining source file.

* _Private access_  
-Entities with this access level can be accessed only within the defining enclosure.  
-The Most restricted access and properties can only be accessed within the current enclosing type

## Links:
* [Great site to help understand Access Controls](https://itnext.io/swift-basic-access-control-a7e97ab25006#:~:text=Internal%20is%20the%20default%20access,the%20inside%20properties%20and%20functions.)