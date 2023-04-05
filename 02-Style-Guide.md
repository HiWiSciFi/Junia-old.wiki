# 1.0 General Information
This style guide only applies for contributing to Junia and *NOT* for your projects using Junia.<br>
This guide sets rules only for actual code/text style and *NOT* for how the actual code should work or what design patterns to use.<br>
These rules are supposed to enable a consisent experience when reading code and to maximize usability of header files.<p>
<b>As of right now the existing Junia code does not fully comply to these rules. Any newly commited code however HAS TO comply.</b>

# 1.1 Indentation
The Tab character ('\t') is used for indentation. For any character counts given, the Tab character is intended as being 4 spaces wide.<br>
*(WARNING: for consistent display across different markdown renderers this document uses 4 spaces for indentation)*<p>
[Comments](#12-comments) and [Inline-Documentation](#13-inline-documentation) are to be indented as much as the code they refer to.<br>
Namespace contents are not indented.<br>
Preprocessor directives are aligned in the leftmost column.<br>
Functions, Classes, Branches, Scopes and Case-Blocks are indented 1 Tab character further than their surrounding Code-Block.<br>
<u>Rule-of-thumb</u>: If your Code-Block is surrounded by braces indent it.<br>
In access specifiers (`public`, `private` and `protected`) and `case` / `default` statements are *NOT* indented. The contents of a case however are.<br>
Example:
```cpp
namespace Junia {

class Ref {
private:
    int refId = 0;

public:
    /**
     * @brief Constructor for...
     * @param value Value to...
    */
    Ref(int value) {
        if (value == 8)
            return;
        switch(value) {
        case 0:
            refId = 3;
            break;
        case 2:
        case 1:
        // This is called whenever value
        // is equal to 1 or 2
            {
                refId = 5;
                break;
            }
        default: refId = -1;
        }
#ifdef _Win32
        {
            DWORD val;
            // ...
        }
#endif
        if (b) {
            Create();
        }
    }
}

} // namespace Junia
```

# 1.2 Comments
To differentiate commented code from actual comments add a space character after the `//` when writing text comments.<br>
Example:
```cpp
// This is an explanation
int a = 5;
//int b = 6;
```
For multiline comments add a `//` at the start of every line to differentiate them from [inline documentation](#13-inline-documentation). <p>
Always add a comment `// namespace <name>` after the closing brace of a namespace on the same line.<br>
Example:
```cpp
namespace Junia {

void Init();
void Terminate();
// ...

} // namespace Junia
```

# 1.3 Inline Documentation
Although [Doxygen](https://www.doxygen.nl/) is not used for documentation generation, in order for code editors to be able to show autocompletion in-line documentation the doxygen `/**` and `@` style is used in header files.<br>
A documentation block starts with a line only containing `/**` and ends with a line only containing `*/` every line inbetween starts with a `*` surrounded by spaces on either side. If there has to be a linebreak inserted in the description, indent after `*` using spaces until the start of the actual description on the line above.<br>
Example:
```cpp
/**
 * @brief Creates a new entity
 * @param traits The traits to apply to the
 *               newly created entity
 * @return true if creation was successful, false
 *         false otherwise
*/
bool CreateEntity(EntityTraits traits);
```
Although technically not required it is highly encouraged to also document non-shipped header files.

# 1.4 TODOs
TODOs are to be formatted as [text comments](#12-comments) starting with `TODO(<username>): ` where `<username>` is replaced by your name or username. Do not assign other users to TODOs except if you have *CLEAR* and *EXPLICIT* permission from that user. Optionally if the TODO refers to a bug or a specific goal you may add brackets containing a clear identifier after the parentheses and before the colon. TODOs should be suffixed with the date they were created in brackets. The Date-Format to use is `[DD-MMM-YY]`.<br>
TODOs are to be placed on the line above whatever they affect.<br>
Example:
```cpp
// TODO(HiWiSciFi)[v2.0.0]: remove [05-Apr-23]
void DeprecatedFunc() {
	// ...
}
```

# 1.5 Character Limit
The general character limit per line is set at 80 characters. To improve code usability with grep and similar tools it is allowed for function declarations to exceed this limit and use up to 120 characters. The 80 character limit also applies to [comments](#12-comments) and [inline documentation](#13-inline-documentation). If you need to add line breaks in your parameters due to this limit you must make sure to keep parameter types and names on the same line.<br>
The only exception to the 120 character line length limit are `using` declarations.

# 1.6 `Using` Declarations
To reduce the use of lengthy types use `using` declarations in the scope of your current class / namespace so that you can shorten the type name.<br>
Example:
```cpp
// bad
std::unordered_map<std::type_index, std::vector<size_t>::iterator>& GetIteratorMap();

// good
using IteratorMapType = std::unordered_map<std::type_index, std::vector<size_t>::iterator>;
IteratorMapType& GetIteratorMap();
```
Using-Declarations may exceed the line chararcter limit as stated [here](#15-character-limit).

# 1.7 Braces
Open braces are always on the same line as the statement they belong to except they define a "freestanding" scope, in which case the opening and closing brace each are on a standalone line.<br>
The braces of a `for`, `do`, `while` or `if` statement may be omitted if their content spans only one statement.<br>
Empty braces have to include a space character and are the only instance where the closing brace may be placed on the same line as the opening brace.<br>
Example:
```cpp
void func() {
    if (debug) return;
    if (x < y) {
        return;
    }
    for (int i = 0; i < x; i++) {
        if (GetValue(x) != y) continue;
    }

    {
        int m = y;
        CreateThing(m);
    }
}

void DoNothing() { }
```
A code block that contains code for multiple platforms has to wrap the code for each platform in a seperate scope so that no variable conflicts on other platforms may occur.<br>
Example:
```cpp
void func() {
    // do stuff...
#ifdef _WIN32
    {
        // windows
        LARGE_INTEGER time;
        QueryPerformanceCounter(&time);
        // ...
    }
#elif defined(__linux__)
    {
        // unix
        struct timespec tspec;
        clock_gettime(CLOCK_MONOTONIC, &tspec);
        // ...
    }
#endif
    // do stuff...
}
```
However keep in mind that multiplatform source files are discouraged (see [code guidelines](/03-Code-Guide.md)).

# 1.8 Pointers and References
Since an object being referred to by pointer or reference changes the amount of memory it uses compared to copying the object, the `*` or `&` indicating a value being a pointer or reference respectively are to be aligned with the type of the object pointed to.<br>
Example:
```cpp
Entity& func(int* val, const Component& comp);
```

# 1.9 Parameters
Function parameters are to be separated by a comma followed by a space.<br>
Example:
```cpp
void func(int x, int y, int z);
```
