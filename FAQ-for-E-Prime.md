**E-Prime won't recognize any of my keyboard or mouse repsonses from SlideObject.**<br>
It is some kind of bug. All you need to do is to set in Duration tab a Prerelease variable to zero. And then (just to be sure) check if you log 

```SlideObject.RESP``` 

in Logging tab (it shouldn't be the case, but to be sure).

**It is possbile to pass varibles across lists?**<br>
Yes, it is. You have to pass this variable as pointer to variable by writing double brackets 

```[[var]]```. 

This method works only in lists. In inline you have use 

```c.GetAttrib("Variable")``` 

if it is global or 

```List1.GetAttrib(List2.GetAttrib("FirstVar"))```.