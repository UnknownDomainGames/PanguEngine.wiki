## 模组的生命周期

### 初始化阶段
|阶段|主要工作|对应事件|
|---|---|---|
|Construction（构造）|创建模组主类实例并自动将其注册到引擎和模组的`EventBus`|无|
|AutoListen（自动监听）|注册`@AutoListen`注解的监听器类|无|
|PreInitialization（预初始化）|在此阶段可处理模组需要注入的对象，载入配置文件等|`ModLifecycleEvent.PreInitialization`|
|Injection（注入）|注入`@Inject`注解的静态字段|无|
|RegistryConstruction（注册表构造）|注册注册表构造器|`ModRegistrationEvent.Construction`|
|RegistrationStart（注册开始）|通知注册阶段的开始|`ModRegistrationEvent.Start`|
|Registration（注册）|注册对象|`ModRegistrationEvent.Register<T>`|
|AutoRegistration（自动注册）|注册`@AutoRegister`注解的对象|无|
|RegistrationFinish（注册结束）|通知注册阶段的结束|`ModRegistrationEvent.Finish`|
|Initialization（初始化）|在此阶段初始化模组|`ModLifecycleEvent.Initialization`|
|PostInitialization（后初始化）|通知模组已初始化完毕|`ModLifecycleEvent.PostInitialization`|

### 卸载阶段（待定）
|阶段|主要工作|对应事件|
|---|---|---|
|Unloading（卸载）|模组卸载|`ModLifecycleEvent.Unloading`|
|Unloaded（已卸载）|模组已卸载，`ModContainer`实例即将回收|`ModLifecycleEvent.Unloaded`|