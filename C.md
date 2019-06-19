# 关键字的使用
## `__attribute__ `
可以利用`__attribute__`对函数声明一些特殊属性，常用的属性：
```
__attribute__ format
__attribute__ noreturn
__attribute__ const
__attribute__ weak
__attribute__ constructor
__attribute__ destructor 

```
参考自：[gcc函数属性](http://gcc.gnu.org/onlinedocs/gcc-4.0.0/gcc/Function-Attributes.html)

### 特殊属性 `format`  
函数定义中，利用__attribute__((format(printf,fmtstr,vars)))对于输入参数的检测，编译程序添加上-Wall选项，打开告警信息，编译的时候，如果检查到输入参数有不匹配，就会有相应的告警信息输出。

format的语法格式为：   
`format (archetype, string-index, first-to-check)`
其中参数的意义：  
archetype：需要进行输入参数检查的函数，常用的有printf、scanf；    
string-index：格式化字符串在函数参数中是第几个；  
first-to-check：需要检查的参数，即'...'变参中，第一个参数在函数参数列表中是第几个；  

```  
#if __GNUC__ >= 3  
#define PRINTF_FUNCTION(fmtstr,vars) __attribute__((format(printf,fmtstr,vars)))  
#else  
#define PRINTF_FUNCTION(fmtstr,vars)  
#endif  

SWITCH_DECLARE(void) switch_log_printf(_In_ switch_text_channel_t channel, _In_z_ const char *file,
									   _In_z_ const char *func, _In_ int line,
									   _In_opt_z_ const char *userdata, _In_ switch_log_level_t level,
									   _In_z_ _Printf_format_string_ const char *fmt, ...) PRINTF_FUNCTION(7, 8);

```
参考自freeswitch代码，PRINTF_FUNCTION(7, 8)，对应的是fmtstr ,vars两个变量，意思地格式化字符是第7个参数，变参从第8个开始。

## 关键字2 

# 代码编写技巧

# 其他
