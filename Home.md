# Tool-base

基础组件，提供一些基础功能以及对原生java中的功能封装。该工具包基本使用原生java进行编写，不依赖第三方库。

## 1.StringTool（字符串工具）

### 1.1 `isEmpty` `isNotEmpty ` `isBlank`  `isNotBlank` 

很明显的方法，就是判断字符是否为空字符串，唯一的区别是Blank会判断空格。基本上三方库中也都有类似的，都是为了不引入第三方库所以又手写了一遍。



## 2.NumberTool（数字工具）

提供了基本的数字常量可以直接使用：

```java
int zero = NumberTool.INT_ZERO;
long one = NumberTool.LONG_ONE;
```

### 2.1 `isZero` `isPositive` `isNegative` `isNonPositive` `isNonNegative`

提供了等于0，大于0，小于0，小于等于0，大于等于0的判断方法。

含有各种类型的重载。

### 2.2 `abs`

修复了Java原生中`Math.abs(Integer.MIN_VALUE)`中依然返回`Integer.MIN_VALUE`的问题。传入`Integer.MIN_VALUE`会返回`Integer.MAX_VALUE`



## 3.ClassTool（类工具）

### 3.1 `existClass`

根据全限定字符串名称来判断类是否存在。

### 3.2 `findAnnotation`

查找类上指定的注解。

如果没有找到则返回null

### 3.1 `findAnnotationField`

查找类中指定注解的字段。

没有找到则返回空列表



## 4.MethodTool（方法工具）

### 4.1 `isLocalMethod`

判定传入的方法名或者方法对象是否为本地方法。（一般可以应用在rpc框架中）



## 5.CollectionTool（集合工具）

### 5.1 `isEmpty` `isNotEmpty`

依然很明显，判断集合是否为空。基本只要实现三方工具库都会提供。



## 6.MapTool（Map工具）

### 6.1 `isEmpty` `isNotEmpty`

同上



## 7.ThreadTool（线程工具）

### 7.1 `sleep`

对原生sleep的封装。不会对外抛中断异常。



## 8.FileTool（文件工具）

### 8.1 `readContentWithResource`

从资源指定位置获取文件内容, 不存在则返回null。

### 8.2 `readFileContent`

读取文件中的内容，返回字符串。

### 8.3 `readStreamContent`

从流中获取内容, 不存在则返回null。



## 9.RetryTool（重试工具）

### 9.1 `execute`

按照指定策略执行重试, 命中指定异常后后执行降级方法。

不指定策略会按照默认策略执行：

> 重试次数：2次
>
> 间隔时长：50ms
>
> 重试指定异常：RetryException
>
> 降级异常：无

使用方式：

```java
RetryPolicy policy = RetryPolicy.builder()
                .retryNum(9)// 重试9次
                .intervalTime(100)// 间隔100ms
                .timeUnit(TimeUnit.MILLISECONDS)
                .retryOnThrow(RetryException.class)// 指定重试异常
                .degradeOnThrow(RuntimeException.class)// 指定降级异常
                .build();
// 按照默认策略执行
RetryTool.execute(xxxService::xxxMethod);
// 按照重试策略执行
RetryTool.execute(policy, xxxService::xxxMethod);
```



## 10.ExecutorTool（执行器工具）

### 10.1 gracefulShutdown

对执行器进行优雅关闭，失败不抛异常。



## 11.ConvertTool（类型转换工具）

### 11.1 convert

对Object实例转换成指定class，类型不一致抛异常。



## 12.ConditionTool（条件工具）🌟🌟🌟

针对工作中业务需求总是增加各种维度的限制，而且随着迭代的增加，条件变得越来越多样，所以自创了表达式的判断方式。如：

```java
"name=syx and a>b"
```

也可以进行复杂的条件书写，如：

```java
"name=syx and (city=beijing or version>1.0.0) and (country=china and (xxx=zzz or yyy=zzz) and year=2014) and a>b and age in [17, 18, 19]"
```

目前，只支持`and`或`or`的连接方式，语义上为了去除模凌两可的表达方式，同一层级的表达式中如果出现了`or`，整体层级都用`or`来表示，如：`a>b and c>d or e>f` 等价于`a>b or c>d or e>f`，如果想要精准表达，请使用括号严格控制，如上可改为`a>b and (c>d or e>f)`。

判断类型支持：`=`、`>`、`<`、`>=`、`<=`、`in`、`not in`

### 12.1 parse

将表达式翻译成`Condition`对象，通过`Condition#evalutae`方式来执行判断是否通过。

示例：

```java
String expression = "name=syx and (city = beijing or version >1.0.0)  and (country=china and (xxx=zzz or yyy=zzz) and year = 2014)   and a>b and age in [17,18,19]";
Condition condition = ConditionTool.parse(expression);

Assert.assertTrue(condition.evaluate(Map.of(
        "name", "syx",
        "city", "beijing",
        "country", "china",
        "yyy", "zzz",
        "year", "2014",
        "a", "c",
        "age", 18
)));
```



### 12.2 translate

将`Condition`翻译成字符串表达式以便于业务观察。

```java
Condition condition = {12.1中的condition};
String str = ConditionTool.translate(condition);
Assert.assertEquals("name=syx and (city=beijing or version>1.0.0) and (country=china and (xxx=zzz or yyy=zzz) and year=2014) and a>b and age in [17, 18, 19]", str);
```

【注】`Condition`类也可以在业务中直接使用，构建特定的表达组，进行判断，如下所示：

```java
Condition condition = ConditionBuilder.builder()
        .and("name", CompareEnum.EQUALS, "syx")
        .or("a", CompareEnum.EQUALS, "b")
        .or(ConditionBuilder.builder()
                .and("c", CompareEnum.EQUALS, "d")
                .and("ccc", CompareEnum.EQUALS, "zzz")
        )
        .or(ConditionBuilder.builder()
                .and(ConditionBuilder.builder()
                        .and("w", CompareEnum.EQUALS, "2")
                        .or("e", CompareEnum.EQUALS, "3")
                )
                .and("q", CompareEnum.EQUALS, "1")
        )
        .build();

boolean evaluate = condition.evaluate(Map.of(
        "name", "aaa",
        "a", "b1",
        "c", "d",
        "ccc", "yyy",
        "e", "3",
        "q", "1"));
Assert.assertTrue(evaluate);
```



## 13.BeanTool（Bean工具）

### 13.1 convertToMap

将对象转换为Map结构，主要是为了上述条件工具而创建的建议参数转换工具。



## 14.ExpressionTool（表达式工具）

很明显也是为了上面的条件工具而创建的。

### 14.1 isParenthesesBalanced

判断字符串中的括号是否成对。

括号支持种类: '()'、'{}'、'[]'

### 14.2 findOutermostBracketsContent

返回第一个最外层括号内的内容。



## 15.ConsoleTool（控制台工具）

### 15.1 println

简易封装控制台输出内容（含有时间信息）。

