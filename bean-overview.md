The bean definition has: class, name, scope, constructor arguments, properties, auto-wiring mode, lazy initialization mode, initialization method and destruction method


ApplicationContext implementations also permit the registration of existing objects that are created outside the container, by users. This is done by accessing the ApplicationContext’s BeanFactory via the method getBeanFactory() which returns the BeanFactory implementation DefaultListableBeanFactory. DefaultListableBeanFactory supports this registration through the methods registerSingleton(..) and registerBeanDefinition(..).


The id attribute allows you to specify exactly one id. Conventionally these names are alphanumeric ('myBean', 'fooService', etc.), but may contain special characters as well. If you want to introduce other aliases to the bean, you can also specify them in the name attribute, separated by a comma (,), semicolon (;), or white space. 

Inner class names: com.example.Foo$Bar


Instantiating beans
Instantiation with a constructor: 
Instantiation with a static factory method:
Instantiation using an instance factory method


DI exists in two major variants, Constructor-based dependency injection and Setter-based dependency injection.

Constructor-based DI is accomplished by the container invoking a constructor with a number of arguments, each representing a dependency. 

Setter-based DI is accomplished by the container calling setter methods on your beans after invoking a no-argument constructor or no-argument static factory method to instantiate your bean.









