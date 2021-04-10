# Performance Coding Tips


## 1. const and restrict

A few guidelines to provide information to the compiler (and the programmer).

Use **const** 

~~~{.c}
const float pi = 3.14;
printf("pi = %f\n", pi);
~~~


Use **__restrict__** type qualifying for non-aliased pointers

~~~{.c}
errno_t examplefunction(
    const char *__restrict__ stringinput
)
{
	printf("string : %s\n", stringinput);
	return RETURN_SUCCESS;
}
~~~


## 2. Function Attributes

For details, see [GCC Common Function Attributes](https://gcc.gnu.org/onlinedocs/gcc/Common-Function-Attributes.html) 

### pure
~~~{.c}
void __attribute__ ((pure)) myfunction()
{
	// function that has no observable effects on the state of the program other than to return a value
}
~~~

### hot
~~~{.c}
void __attribute__ ((hot)) myfunction()
{
	// some performance-critical code
}
~~~

### cold
~~~{.c}
void __attribute__ ((cold)) myfunction()
{
	// some non-performance-critical code
}
~~~