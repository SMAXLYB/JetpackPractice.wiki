## Hilt
> Hilt是一个依赖注入库。
### 注解使用
#### @Inject
依赖注入的方式可以分为2种，一种是构造函数注入(constructor)，另一种是字段注入（setter），还有就是方法注入（很少使用，不提），使用@Inject注解指定注入依赖项的方式，但具体谁来提供这个依赖暂时不用管。例子：
```kotlin
public class Car {

   // 当构造函数的权限是public+仅有一个无参构造函数时，可以省略@Inject
   @Inject public Car(Engine engine) { ... }
  
   // 字段不能为final
   @Inject private Provider<Seat> seatProvider;
  
   // Injectable package-private method
   @Inject void install(Windshield windshield, Trunk trunk) { ... }
}
```
