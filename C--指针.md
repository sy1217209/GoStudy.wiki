## C++指针

每一个变量都有一个内存位置，每一个内存位置都定义了可使用连接号&运算符访问的地址，它表示了在在内存中的一个地址。

指针是一个变量，其值是另一个变量的地址，即内存位置的直接地址。就像其他变量或者常量一样，必须在使用指针存储其他变量之前，对其进行声明。
例如，
```c++
int *ip;//一个整型的指针
double *dp;//一个double型的指针
float *fp;//一个浮点型的指针
char *ch;//一个字符型的指针
```

所有指针的值的实际数据类型，不管是整型、浮点型、字符型，还是其他类型，都是一样的，都是一个代表内存地址的常的十六进制数。不同数据类型的指针之间唯一不同的是，指针所指向的变量或者常量的数据类型不同。

使用指针时会频繁进行以下几个操作：
- 定义一个指针变量；
- 把变量地址赋值给指针；
- 访问指针变量中的可用地址的值；
```c++
#include <iostream>
 
using namespace std;
 
int main ()
{
   int  var = 20;   // 实际变量的声明
   int  *ip;        // 指针变量的声明
 
   ip = &var;       // 在指针变量中存储 var 的地址
 
   cout << "Value of var variable: ";
   cout << var << endl;
 
   // 输出在指针变量中存储的地址
   cout << "Address stored in ip variable: ";
   cout << ip << endl;
 
   // 访问指针中地址的值
   cout << "Value of *ip variable: ";
   cout << *ip << endl;
 
   return 0;
}
```

---
## 空指针
在变量声明的时候，如果没有确切的地址可以赋值，为指针变量赋值一个nULL是个良好的编程习惯。赋值为NULL的指针被称为空指针。
例如，int *ptr = NULL;

在大多数操作系统上，，程序不允许访问地址为0的内存，因为该内存是操作系统保留的。

然而，内存地址0有特别重要的意义，它表明该指针不指向一个可访问的内存地址。

如需要检查一个控指针：
```c++
if (ptr) //如果ptr为非空，则执行
if (!ptr) //如果ptr为空，则执行

---

## 指针运算符

指针其实质就是一个用数值表示的地址，可以对指针进行四种运算符++，--，+，-

假设Ptr是一个指向地址1000的整型指针，是一个32位的整数，则ptr++后，ptr指向位置1004，因为每加一次，它都将指向下一个整数位置，即当前位置向后移动4个字节。

如果ptr指向一个地址为1000的字符，则ptr++后，指向的字符位置时1001.

**递增一个指针**

我们喜欢在程序中使用指针替代数组，因为变量指针可以递增，而数组不行，因为数组是一个常量指针。

```c++
#include <iostream>
 
using namespace std;
const int MAX = 3;
 
int main ()
{
   int  var[MAX] = {10, 100, 200};
   int  *ptr;
 
   // 指针中的数组地址
   ptr = var;
   for (int i = 0; i < MAX; i++)
   {
      cout << "Address of var[" << i << "] = ";
      cout << ptr << endl;
 
      cout << "Value of var[" << i << "] = ";
      cout << *ptr << endl;
 
      // 移动到下一个位置
      ptr++;
   }
   return 0;
}
```

指针和数组是密切相关的，事实上，指针和数组在很多情况下是可以互换的。

例如，一个指向数组开头的指针，可以通过使用指针的算术运算或者数组索引来访问数组。

---

## 指针型数组

一个由三个整数组成的数组：int var[3]={10,100,200}

当我们想要让数组存储指向int或者char或者其他数据类型的指针时，可以使用指向整数的指针数组的声明：

**`整型数组，字符型数组，指针型数组，浮点型数组`**

指针数组的声明：int *ptr[3];

这里，把ptr声明为一个数组，由3个整数指针构成，ptr当中的每个元素，都是一个指向int值的指针。


char *ptr[3];数组中的每个元素都是一个char型指针。


## 传递指针给函数

**能接受指针作为参数的函数，也能接受数组作为参数**
```c++
#include <iostream>
using namespace std;
 
// 函数声明
double getAverage(int *arr, int size);
 
int main ()
{
   // 带有 5 个元素的整型数组
   int balance[5] = {1000, 2, 3, 17, 50};
   double avg;
 
   // 传递一个指向数组的指针作为参数
   avg = getAverage( balance, 5 ) ;
 
   // 输出返回值
   cout << "Average value is: " << avg << endl; 
    
   return 0;
}
 
double getAverage(int *arr, int size)
{
  int    i, sum = 0;       
  double avg;          
 
  for (i = 0; i < size; ++i)
  {
    sum += arr[i];
   }
 
  avg = double(sum) / size;
 
  return avg;
}
```

## 从函数返回指针

C++ 不支持在函数外返回局部变量的地址，除非定义局部变量为 static 变量。


```c++
现在，让我们来看下面的函数，它会生成 10 个随机数，并使用表示指针的数组名（即第一个数组元素的地址）来返回它们，具体如下：
#include <iostream>
#include <ctime>
#include <cstdlib>
 
using namespace std;
 
// 要生成和返回随机数的函数
int * getRandom( )
{
  static int  r[10];
 
  // 设置种子
  srand( (unsigned)time( NULL ) );
  for (int i = 0; i < 10; ++i)
  {
    r[i] = rand();
    cout << r[i] << endl;
  }
 
  return r;
}
 
// 要调用上面定义函数的主函数
int main ()
{
   // 一个指向整数的指针
   int *p;
 
   p = getRandom();
   for ( int i = 0; i < 10; i++ )
   {
       cout << "*(p + " << i << ") : ";
       cout << *(p + i) << endl;
   }
 
   return 0;
}

```



