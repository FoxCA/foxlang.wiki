Integer is a class which inherits from BasicObject.

as of now it looks like this:
```cpp
class Integer : public BaseObject{
	public:
		int val = 0;
		Integer(int val = 0);
		virtual BaseObject * __add__(BaseObject * other);
		virtual BaseObject * __sub__(BaseObject * other);
		virtual BaseObject * __mul__(BaseObject * other);
		virtual BaseObject * __div__(BaseObject * other);
		virtual BaseObject * __pow__(BaseObject * other);
		virtual BaseObject * __mod__(BaseObject * other);

		virtual std::string __type__();
		virtual BaseObject * __copy__();

};```

the Integer can be used by `#include <Integer.h>`. here is an example of it in use:
```cpp
	BaseObject * a = new Integer(3);
	BaseObject * b = new Integer(2);
	BaseObject * c = a->__sub__(b); 
        //result: c = 1
```