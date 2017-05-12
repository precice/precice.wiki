### General
* Main rule: orient yourself on the already written code.
* CamelCase notation is used, no underlines please.
* Pay attention to compiler generated warnings and try to fix them.
* In case you can't fix a unused variable warning, e.g. with range based for loops, you can use ```std::ignore = vertex; // Silence unused variable warning```.
* Use `std::vector::empty()` to check for emptiness, not `vector.size() == 0`. `empty()` is guaranteed to be O(1) for all STL container classes. Furthermore, it says what you are actually doing.
* Use `#pragma once` as an include guard.
* Use ```std::make_shared``` for creating smart pointers? Why: [Difference in make_shared and normal shared_ptr in C++](http://stackoverflow.com/questions/18301511/stdshared-ptr-initialization-make-sharedfoo-vs-shared-ptrtnew-foo)

### Indention
* Use 2 Spaces to indent, do not use tabs.
* Do not indent ```namespace```.
* For Emacs you can use this indention style
```
(setq c-basic-offset 2)
(c-add-style "my-cc-style"
             '("bsd" (c-offsets-alist . (
                                         (innamespace . 0)
                                         (namespace-open . 0)
                                         (namespace-close . 0)
                                         (cpp-macro . 0) ; indent macros like the surrounding code
                                         ))))
(setq c-default-style "my-cc-style")
```

### Code Documentation
We use [Doxygen](https://www.stack.nl/~dimitri/doxygen/manual/index.html) for documentation, which allows various ways of code documentation, e.g.
```
/// A brief doc string, just one line
/** Some more elaborate description following, it is optional
* @param[in] i Parameter going into the function
* @param[out] o Parameter coming from the function
* @param x One more parameter
*/
void foo(int i, double o, bool x);
```

### Static Code Analysis
Running a tool like [Cppcheck](http://cppcheck.sourceforge.net/) is quick, easy and can detect some errors and bad programming practice. Simply run ```cppcheck --enable=all .``` inside ```precice/src``` or inside the directory you're working.
