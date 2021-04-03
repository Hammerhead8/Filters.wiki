# Guidelines
The following coding standard is to be used for this project:
* Variable names:  `variable_name`
* Function names:  `functionName ()`. Note the space between the function name and the parentheses.
* Class names:  `ClassName`
* `enum` style:  name style is CamelCase, and member style is `MEMBER_NAME`. Presently enum is not used but this is the style to be followed if it is used in the future. It is the same as the style for class names.
* Use braces for every loop and conditional statement, even if it contains only one line.
* If the size of an array is known at compile time, use a plain array. Otherwise, use `std::vector`.
* Use tab for indentation.
* Always use a space between a function name, `if`, or a loop and the parentheses.
* Always put the open brace `{` in column one for functions but leave it inline for conditionals and loops.
* Keep the function name, class name, and return type on separate lines.
```
class
NewFilter
{
        public:
                ...

        private:
                ...
};

int
main ()
{
	if (...) {
		...
	}
        else if (...) {
                ...
        }
        else {
                ...
        }

	for (...) {
		...
	}

        while (...) {
                ...
        }
}
```