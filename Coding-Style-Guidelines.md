If you are a contributor to the SLProject please follow the following coding style:

**Naming Convention**

 * Everything is in English (names, comments just everything!)
 * All data type names (classes, structs, typedefs & enums) begin with a big SL
 * All class headers are within a file of the same name with the extension .h
 * All class implementations are within a file of the same name with the extension .cpp
 * All method names begin with a small letter
 * All private member variables begin with an underscore (e.g.: _sceneViewCamera)
 * All setters have the same name as the member variable without the underscore
 * All getters have the same name as the member variable without the underscore
 * All names use camel case (e.g.: camelCase(), SLSceneView)
 * All classes should use initialization lists for non basic types to increase efficency                                         
 * Pointer and referenc symbols are always on the left (Type\* ptr, Type& ref)
 * When declaring multiple pointers or references always use a new line per variable. Don't do this: Type\* ptr, \*ptr2, \*ptr2;
 * If a variable has a unit append it to the variable name (angleRAD, angleDEG, speedKMH)
 * Try to use short names for variable that are used very often.
 * The std name space is included.
 * Basic types are redefined with typedefs in SL.h (SLint for int etc.)
 * Standard containers typedefed and begin with: 
   * SLV: typedef std::vector<SLMesh*>  SLVMesh;
   * SLL: typedef std::list<SLMesh*>  SLLMesh;
   * SLM: typedef std::map<int, SLMesh*> SLMMesh;
   * SLQ: typedef std::queue<SLMesh*>  SLQMesh;

**Formatting**

 * IDENTIFICATION: 4 SPACES, NO TAB SIGNS
 * BRACES: IN FRONT OF THE BLOCK
 * First line: On the same or the next line of the opening brace
 * Parameters: No space after ( and before ).
 * One space after keywords (if, for, do, while, switch, ...)
 * One space before and after all types of operators
 * Line break if line is longer than 80 characters.
 * Short code after if, for or while can be on the same line without braces:

```c++
void SLExampleClass::exampleMethod(SLint index, SLfloat speedKMH, SLCamera* camera)
{	
    if (index == 1) return;

    if (index == 2)
        return;

    if (index == 3)
    {   return;
    }

    if (index == 4)
    {	
        return;
    }
}
```

**Commenting**
 * Comment as much as necessary.
 * We use the [Doxygen](http://www.stack.nl/~dimitri/doxygen) tool for the source code documentation.
 * Comment code objects (classes, structs, members & methods) with Doxygen tags:
   * The short comment tag before a code object is //!
   * The short comment tag behind a code object is //!<
   * The long comment tag is /\*< ... \*/
   * Comment a class with a short AND a long comment in the header file
   * Comment all member variables with a short comment behind the member in the header file
   * Comment all methods with a short and/or long comment in the implementation file 

```c++
//! The SLExampleClass is just an example for commenting.
/*! This example class serves as an example how we use the Doxygen tags
to comment the different code objects. Classes must use always have a short
and a long comment.
*/
class SLExampleClass
{
    public:
        void exampleMethode (int index);

    private:
        int _index;   //!< The index is an example member

}

//! The exampleMethod is just an example with a short comment
void SLExampleClass::exampleMethod(SLint index)
{	
    _index = index;
}
```