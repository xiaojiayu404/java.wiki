## MarkDown简要用法
* 代码段高亮
> 用法：用 \`\`\`  \`\`\`包裹一段代码(也可每行开头四个空格)，并指定一种语言.<br>

    ``` java
    public class HelloWorld {
        public static void main(String[] args) {
            System.out.println("Hello World");
        }
    }
    ``` 



> 效果
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
``` 
* 引用
> 用法：行首使用 \> 加上一个空格表示引用一个段落，可嵌套

     > 引用
     > > 我再引用

> 效果

> 引用
> > 我再引用

* 分隔线
> 用法：在一行连续使用三个或以上_或*

    ---
    ***
> 效果

---
***

* 强调
> 用法：

    *斜体*
    **粗体**
    _斜体_
    __粗体__

> 效果

*斜体*
**粗体**
_斜体_
__粗体__

* 链接
> 用法：

1. 文字链接
```
 Inline:
 [谷歌](https://www.google.com) 

```

> 效果

Inline:
[谷歌](https://www.google.com) 

2. 显式链接:使用尖括号<>包含住一段地址或者邮箱
```
 谷歌:<http://www.google.com>
```  

> 效果

谷歌:<http://www.google.com>

* 转义字符
> 用法：
```
\\   反斜杠
\`   反引号
\*   星号
\_   下划线
\{\} 大括号
\[\] 中括号
\(\) 小括号
\#   井号
\+   加号
\-   减号
\.   英文句号
\!   感叹号
```
