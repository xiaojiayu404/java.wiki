## Java内部类

> 什么是内部类？
```java
内部类就是定义在另外一个类里面的类。与之对应，包含内部类的类被称为外部类
```
> 内部类的主要作用
```java
1. 内部类提供了更好的封装，可以把内部类隐藏在外部类之内，不允许同一个包中的其他类访问该类

2. 内部类的方法可以直接访问外部类的所有数据，包括私有的数据

3. 内部类所实现的功能使用外部类同样可以实现，只是有时使用内部类更方便
```
> 内部类示例
```java
//外部类
public class inner {
    private String name;
    {
        name="qinjsh";
    }

//内部类
    public class inner2{
        String name="xiaojiayu";
        public void print(){
            //访问外部类中变量 需要用外部类名.this
            System.out.println(" 外部类的name是:"+inner.this.name);
            //访问内部类中变量
            System.out.println(" 内部类的name是:"+name);
        }
    }

    public static void main(String[] args){
        //创建外部内对象
        inner demo = new inner();
        //创建内部类对象
        inner2 demo2 = demo.new inner2();
        //调用内部类中的方法
        demo2.print();
    }

}
```