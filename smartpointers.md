Need of Smart Pointers
- Forget to deallocate the allocated resources
- Early return statements 

- A Smart pointer is a composition class that is designed to manage dynamically allocated memory and ensure that memory gets deleted when the smart pointer object goes out of scope

- Deleting a Nullptr is okay as it does nothing 


R - value vs L - value
- L values objects have a permanent memory address , They exist beyond a single expression 

- They dont have permanent memory address , 5 , x + y  ;

int &ref  = 5 // error because 5 is temporary ,  5 vanishes as line ends , ref is pointing to ghost 

const int &ref = 5 ( allowed by compiler , extends the lifespan of 5);


-R - value reference variables are L - value

-If it has a name, it is an lvalue. This is the golden rule. Even if a variable is declared as an r-value reference (&&), the moment you use its name in an expression, that expression is evaluated as an lvalue.

-Type and Value Category are independent. A variable's type can be int&&, but evaluating that variable yields an lvalue expression.

-R-value references cannot bind to L-values. Because ref evaluates as an lvalue, passing it to fun(ref) will refuse to match fun(int&&). It will fall back to fun(const int&) because const l-value references can bind to anything.

-The purpose of && parameters: When you write a function like void fun(int&& param), you are saying, "I accept a temporary object, and I reserve the right to gut it and steal its resources." Inside the body of fun, param has a name, so inside the function, param acts as an lvalue.

-Never return R value or L value reference 

Non-const L-value reference (int&): The Strict Modifier. It demands a named, persistent variable. It refuses temporaries because modifying a temporary is pointless (it dies immediately anyway).

Const L-value reference (const int&): The Universal Catcher. It promises never to modify the data. Because it makes this promise, the compiler allows it to bind to anything—named variables or temporaries. If it binds to a temporary, the compiler magically extends the temporary's life to match the reference.

R-value reference (int&&): The Thief. It demands a temporary. It absolutely refuses named variables to protect you from accidentally gutting an object you might want to use again.

Const R-value reference (const int&&): The Useless Oddity. While case H (const int&& ref8{ 5 };) compiles perfectly fine, it is almost never used in real C++. You use && to steal data (which requires modifying the temporary). If you make it const, you can't modify it, meaning you can't steal from it. You would just use const int& instead.



