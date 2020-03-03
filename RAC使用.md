Welcome to the RACTest wiki!
### 1.ReactiveCocoa简介

ReactiveCocoa（简称为`RAC`）,是由Github开源的一个应用于iOS和OS开发的新框架。

### 2.ReactiveCocoa作用

在我们iOS开发过程中，经常会响应某些事件来处理某些业务逻辑，例如按钮的点击，上下拉刷新，网络请求，属性的变化（通过KVO）或者用户位置的变化（通过CoreLocation）。但是这些事件都用不同的方式来处理，比如action、delegate、KVO、callback等。

其实这些事件，都可以通过RAC处理，ReactiveCocoa为事件提供了很多处理方法，而且利用RAC处理事件很方便，可以把要处理的事情，和监听的事情的代码放在一起，这样非常方便我们管理，就不需要跳到对应的方法里。非常符合我们开发中`高聚合，低耦合`的思想。

### 3.编程思想

在开发中我们也不能太依赖于某个框架，否则这个框架不更新了，导致项目后期没办法维护，比如之前Facebook提供的`Three20框架`，在当时也是神器，但是后来不更新了，也就没什么人用了。因此我感觉学习一个框架，还是有必要了解它的`编程思想`。

先简单介绍下目前咱们已知的`编程思想`。

3.1 `面向过程`：处理事情以过程为核心，一步一步的实现。

3.2 `面向对象`：万物皆对象

3.3 `链式编程思想`：是将多个操作（多行代码）通过点号(.)链接在一起成为一句代码,使代码可读性好。a(1).b(2).c(3)

*	`链式编程特点`：方法的返回值是block,block必须有返回值（本身对象），block参数（需要操作的值）

*	`代表`：masonry框架。

3.4 `响应式编程思想`：不需要考虑调用顺序，只需要知道考虑结果，类似于蝴蝶效应，产生一个事件，会影响很多东西，这些事件像流一样的传播出去，然后影响结果，借用面向对象的一句话，万物皆是流。

*	`代表`：KVO运用。

3.5 `函数式编程思想`：是把操作尽量写成一系列嵌套的函数或者方法调用。

*	`函数式编程本质`:就是往方法中传入Block,方法中嵌套Block调用，把代码聚合起来管理
*	`函数式编程特点`：每个方法必须有返回值（本身对象）,把函数或者Block当做参数,block参数（需要操作的值）block返回值（操作结果）

*	`代表`：ReactiveCocoa。

### 4.ReactiveCocoa编程思想
ReactiveCocoa结合了几种编程风格：

`函数式编程（Functional Programming）`

`响应式编程（Reactive Programming）`

所以，你可能听说过ReactiveCocoa被描述为函数响应式编程（FRP）框架。

以后使用RAC解决问题，就不需要考虑调用顺序，直接考虑结果，把每一次操作都写成一系列嵌套的方法中，使代码高聚合，方便管理。


### 5.ReactiveCocoa常见类。

* RACSiganl
* RACSubscriber
* RACDisposable
* RACSubject
* RACReplaySubject
* RACCommand
* RACMulticastConnection
* RACScheduler
* RACUnit
* RACEvent

集合类

* RACTuple
* RACSequence
***

 * RACSignal :信号
学习框架首要之处:个人认为先要搞清楚框架中常用的类，在RAC中最核心的类RACSiganl
*	`RACSiganl简单使用:`
```
    // RACSignal使用步骤：
    // 1.创建信号 + (RACSignal *)createSignal:(RACDisposable * (^)(id<RACSubscriber> subscriber))didSubscribe
    // 2.订阅信号,才会激活信号. - (RACDisposable *)subscribeNext:(void (^)(id x))nextBlock
    // 3.发送信号 - (void)sendNext:(id)value


    // RACSignal底层实现：
    // 1.创建信号，首先把didSubscribe保存到信号中，还不会触发。
    // 2.当信号被订阅，也就是调用signal的subscribeNext:nextBlock
    // 2.2 subscribeNext内部会创建订阅者subscriber，并且把nextBlock保存到subscriber中。
    // 2.1 subscribeNext内部会调用siganl的didSubscribe
    // 3.siganl的didSubscribe中调用[subscriber sendNext:@1];
    // 3.1 sendNext底层其实就是执行subscriber的nextBlock

    // 1.创建信号
    RACSignal *siganl = [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {

        // block调用时刻：每当有订阅者订阅信号，就会调用block。

        // 2.发送信号
        [subscriber sendNext:@1];

        // 如果不在发送数据，最好发送信号完成，内部会自动调用[RACDisposable disposable]取消订阅信号。
        [subscriber sendCompleted];

        return [RACDisposable disposableWithBlock:^{

            // block调用时刻：当信号发送完成或者发送错误，就会自动执行这个block,取消订阅信号。

            // 执行完Block后，当前信号就不在被订阅了。

            NSLog(@"信号被销毁");

        }];
    }];

    // 3.订阅信号,才会激活信号.
    [siganl subscribeNext:^(id x) {
        // block调用时刻：每当有信号发出数据，就会调用block.
        NSLog(@"接收到数据:%@",x);
    }];

```
 
* RACSubscriber :订阅者 
用于发送信号，这是一个协议，不是一个类，只要遵守这个协议，并且实现方法才能成为订阅者。通过create创建的信号，都有一个订阅者，帮助他发送数据。

* RACDisposable :用于取消订阅或者清理资源，当信号发送完成或者发送错误的时候，就会自动触发它。也可以手动取消
```
    // 1.创建信号
    RACSignal *signal = [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        // 3.发送信号
        [subscriber sendNext:@"ws"];
        // 4.取消信号，如果信号想要被取消，就必须返回一个RACDisposable
        // 信号什么时候被取消：1.自动取消，当一个信号的订阅者被销毁的时候机会自动取消订阅，2.手动取消，
        //block什么时候调用：一旦一个信号被取消订阅就会调用
        //block作用：当信号被取消时用于清空一些资源
        return [RACDisposable disposableWithBlock:^{
            NSLog(@"取消订阅");
        }];
    }];
    // 2. 订阅信号
    //subscribeNext
    // 把nextBlock保存到订阅者里面
    // 只要订阅信号就会返回一个取消订阅信号的类
    RACDisposable *disposable = [signal subscribeNext:^(id x) {
        // block的调用时刻：只要信号内部发出数据就会调用这个block
        NSLog(@"======%@", x);
    }];
    // 取消订阅
    [disposable dispose];
``` 
* RACSubject :信号提供者，自己可以充当信号，又能发送信号。
*	`使用场景`:通常用来代替代理 感觉有点像block呢 

* RACReplaySubject :重复提供信号类，RACSubject的子类。

*   `RACReplaySubject`与`RACSubject`区别:
    *   RACReplaySubject可以先发送信号，在订阅信号，RACSubject就不可以。
*	`使用场景一`:如果一个信号每被订阅一次，就需要把之前的值重复发送一遍，使用重复提供信号类。
*	`使用场景二`:可以设置capacity数量来限制缓存的value的数量,即只缓充最新的几个值。

*	`RACSubject和RACReplaySubject简单使用:`

```
    // RACSubject使用步骤
    // 1.创建信号 [RACSubject subject]，跟RACSiganl不一样，创建信号时没有block。
    // 2.订阅信号 - (RACDisposable *)subscribeNext:(void (^)(id x))nextBlock
    // 3.发送信号 sendNext:(id)value

    // RACSubject:底层实现和RACSignal不一样。
    // 1.调用subscribeNext订阅信号，只是把订阅者保存起来，并且订阅者的nextBlock已经赋值了。
    // 2.调用sendNext发送信号，遍历刚刚保存的所有订阅者，一个一个调用订阅者的nextBlock。

    // 1.创建信号
    RACSubject *subject = [RACSubject subject];

    // 2.订阅信号
    [subject subscribeNext:^(id x) {
        // block调用时刻：当信号发出新值，就会调用.
        NSLog(@"第一个订阅者%@",x);
    }];
    [subject subscribeNext:^(id x) {
        // block调用时刻：当信号发出新值，就会调用.
        NSLog(@"第二个订阅者%@",x);
    }];

    // 3.发送信号
    [subject sendNext:@"1"];


    // RACReplaySubject使用步骤:
    // 1.创建信号 [RACSubject subject]，跟RACSiganl不一样，创建信号时没有block。
    // 2.可以先订阅信号，也可以先发送信号。
    // 2.1 订阅信号 - (RACDisposable *)subscribeNext:(void (^)(id x))nextBlock
    // 2.2 发送信号 sendNext:(id)value

    // RACReplaySubject:底层实现和RACSubject不一样。
    // 1.调用sendNext发送信号，把值保存起来，然后遍历刚刚保存的所有订阅者，一个一个调用订阅者的nextBlock。
    // 2.调用subscribeNext订阅信号，遍历保存的所有值，一个一个调用订阅者的nextBlock

    // 如果想当一个信号被订阅，就重复播放之前所有值，需要先发送信号，在订阅信号。
    // 也就是先保存值，在订阅值。

    // 1.创建信号
    RACReplaySubject *replaySubject = [RACReplaySubject subject];

    // 2.发送信号
    [replaySubject sendNext:@1];
    [replaySubject sendNext:@2];

    // 3.订阅信号
    [replaySubject subscribeNext:^(id x) {

        NSLog(@"第一个订阅者接收到的数据%@",x);  // 执行2次分别输出1，2
    }];

    // 订阅信号
    [replaySubject subscribeNext:^(id x) {

        NSLog(@"第二个订阅者接收到的数据%@",x);  // 执行2次分别输出1，2
    }];

```

*	`RACSubject替换代理`

```
	// 需求:
	// 1.给当前控制器添加一个按钮，modal到另一个控制器界面
	// 2.另一个控制器view中有个按钮，点击按钮，通知当前控制器

步骤一：在第二个控制器.h，添加一个RACSubject代替代理。
@interface TwoViewController : UIViewController

@property (nonatomic, strong) RACSubject *delegateSignal;

@end

步骤二：监听第二个控制器按钮点击
@implementation TwoViewController
- (IBAction)notice:(id)sender {
    // 通知第一个控制器，告诉它，按钮被点了

     // 通知代理
    if (self.delegateSignal) {
        [self.delegateSignal sendNext:nil];
    }
}
@end

步骤三：在第一个控制器中，监听跳转按钮，给第二个控制器的代理信号赋值，并且监听.

@implementation OneViewController
- (IBAction)btnClick:(id)sender {

    // 创建第二个控制器
    TwoViewController *twoVc = [[TwoViewController alloc] init];

    // 设置代理信号
    twoVc.delegateSignal = [RACSubject subject];

    // 订阅代理信号
    [twoVc.delegateSignal subscribeNext:^(id x) {

        NSLog(@"点击了通知按钮");
    }];

    // 跳转到第二个控制器
    [self presentViewController:twoVc animated:YES completion:nil];

}
@end

怎么看着有点像block呢 。。。。。。。。。。

```

* RACCommand :
:RAC中用于处理事件的类，可以把事件如何处理,事件中的数据如何传递，包装到这个类中，他可以很方便的监控事件的执行过程。例如按钮点击事件，网络请求等
`RACCommand简单使用`

```
 	// 一、RACCommand使用步骤:
    // 1.创建命令 initWithSignalBlock:(RACSignal * (^)(id input))signalBlock
    // 2.在signalBlock中，创建RACSignal，并且作为signalBlock的返回值
    // 3.执行命令 - (RACSignal *)execute:(id)input

    // 二、RACCommand使用注意:
    // 1.signalBlock必须要返回一个信号，不能传nil.
    // 2.如果不想要传递信号，直接创建空的信号[RACSignal empty];
    // 3.注意：RACCommand中信号如果数据传递完，必须调用[subscriber sendCompleted]，这时命令才会执行完毕，否则永远处于执行中。

    // 三、RACCommand设计思想：内部signalBlock为什么要返回一个信号，这个信号有什么用。
    // 1.在RAC开发中，通常会把网络请求封装到RACCommand，直接执行某个RACCommand就能发送请求。
    // 2.当RACCommand内部请求到数据的时候，需要把请求的数据传递给外界，这时候就需要通过signalBlock返回的信号传递了。

    // 四、如何拿到RACCommand中返回信号发出的数据。
    // 1.RACCommand有个执行信号源executionSignals，这个是signal of signals(信号的信号),意思是信号发出的数据是信号，不是普通的类型。
    // 2.订阅executionSignals就能拿到RACCommand中返回的信号，然后订阅signalBlock返回的信号，就能获取发出的值。

    // 五、监听当前命令是否正在执行executing

    // 六、使用场景,监听按钮点击，网络请求


	// 1.创建命令
    RACCommand *command = [[RACCommand alloc] initWithSignalBlock:^RACSignal *(id input) {


        NSLog(@"执行命令");

        // 创建空信号,必须返回信号
        //        return [RACSignal empty];

        // 2.创建信号,用来传递数据
        return [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {

            [subscriber sendNext:@"请求数据"];

            // 注意：数据传递完，最好调用sendCompleted，这时命令才执行完毕。
            [subscriber sendCompleted];

            return nil;
        }];

    }];



    // 3.执行命令
    [self.conmmand execute:@1];

    // 4.订阅RACCommand中的信号
    [command.executionSignals subscribeNext:^(id x) {

        [x subscribeNext:^(id x) {

            NSLog(@"%@",x);
        }];

    }];

    // RAC高级用法
    // switchToLatest:用于signal of signals，获取signal of signals发出的最新信号,也就是可以直接拿到RACCommand中的信号
    [command.executionSignals.switchToLatest subscribeNext:^(id x) {

        NSLog(@"%@",x);
    }];

    // 5.监听命令是否执行完毕,默认会来一次，可以直接跳过，skip表示跳过第一次信号。
    [[command.executing skip:1] subscribeNext:^(id x) {

        if ([x boolValue] == YES) {
            // 正在执行
            NSLog(@"正在执行");

        }else{
            // 执行完成
            NSLog(@"执行完成");
        }

    }];

```


* RACMulticastConnection :
用于当一个信号，被多次订阅时，为了保证创建信号时，避免多次调用创建信号中的block，造成副作用，可以使用这个类处理。
`使用注意`:RACMulticastConnection通过RACSignal的-publish或者-muticast:方法创建.
`RACMulticastConnection简单使用`:

 
```
    // RACMulticastConnection使用步骤:
    // 1.创建信号 + (RACSignal *)createSignal:(RACDisposable * (^)(id<RACSubscriber> subscriber))didSubscribe
    // 2.创建连接 RACMulticastConnection *connect = [signal publish];
    // 3.订阅信号,注意：订阅的不在是之前的信号，而是连接的信号。 [connect.signal subscribeNext:nextBlock]
    // 4.连接 [connect connect]

    // RACMulticastConnection底层原理:
    // 1.创建connect，connect.sourceSignal -> RACSignal(原始信号)  connect.signal -> RACSubject
    // 2.订阅connect.signal，会调用RACSubject的subscribeNext，创建订阅者，而且把订阅者保存起来，不会执行block。
    // 3.[connect connect]内部会订阅RACSignal(原始信号)，并且订阅者是RACSubject
    // 3.1.订阅原始信号，就会调用原始信号中的didSubscribe
    // 3.2 didSubscribe，拿到订阅者调用sendNext，其实是调用RACSubject的sendNext
    // 4.RACSubject的sendNext,会遍历RACSubject所有订阅者发送信号。
    // 4.1 因为刚刚第二步，都是在订阅RACSubject，因此会拿到第二步所有的订阅者，调用他们的nextBlock


    // 需求：假设在一个信号中发送请求，每次订阅一次都会发送请求，这样就会导致多次请求。
    // 解决：使用RACMulticastConnection就能解决.

    // 1.创建请求信号
   RACSignal *signal = [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        //发送请求
        return nil;
    }];

    // 2.订阅信号
    [signal subscribeNext:^(id x) { // 第一次订阅
       //接收数据
    }];

    [signal subscribeNext:^(id x) { // 第二次订阅
       //接收数据
    }];

    // 3.运行结果，会执行两遍发送请求，也就是每次订阅都会发送一次请求


    // RACMulticastConnection:解决重复请求问题
    // 1.创建信号
    RACSignal *signal = [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        //发送请求
        [subscriber sendNext:@1];
        return nil;
    }];

    // 2.创建连接
    RACMulticastConnection *connect = [signal publish];

    // 3.订阅信号，
    // 注意：订阅信号，也不能激活信号，只是保存订阅者到数组，必须通过连接,当调用连接，就会一次性调用所有订阅者的sendNext:
    [connect.signal subscribeNext:^(id x) {
        //订阅信号1
    }];

    [connect.signal subscribeNext:^(id x) {
        //订阅信号2
    }];

    // 4.连接,激活信号
    [connect connect];

```

* RACScheduler :RAC中的队列，用GCD封装的。

* RACUnit :表⽰stream不包含有意义的值,也就是看到这个，可以直接理解为nil.

* RACEvent: 把数据包装成信号事件(signal event)。它主要通过RACSignal的-materialize来使用。

> 集合类
* RACTuple :元组类
类似NSArray

* RACSequence :RAC中的集合类，用于代替NSArray,NSDictionary,可以使用它来快速遍历数组和字典。

**RACSequence和RACTuple简单使用**

```
    // 1.遍历数组
    NSArray *numbers = @[@1,@2,@3,@4];

    // 第一步: 把数组转换成集合RACSequence numbers.rac_sequence
    // 第二步: 把集合RACSequence转换RACSignal信号类,numbers.rac_sequence.signal
    // 第三步: 订阅信号，激活信号，会自动把集合中的所有值，遍历出来。
    [numbers.rac_sequence.signal subscribeNext:^(id x) {
        NSLog(@"%@",x); // 1,2,3,4
    }];


    // 2.遍历字典,遍历出来的键值对会包装成RACTuple(元组对象)
    NSDictionary *dic = @{@"name":@"mzl",@"age":@18};
    [dic.rac_sequence.signal subscribeNext:^(RACTuple *x) {

        // 解包元组，会把元组的值，按顺序给参数里面的变量赋值
        RACTupleUnpack(NSString *key,NSString *value) = x;

        // 相当于以下写法
//        NSString *key = x[0];
//        NSString *value = x[1];

        NSLog(@"%@ %@",key,value);

    }];


    // 3.字典转模型
  
    // rac_sequence注意点：调用subscribeNext，并不会马上执行nextBlock，而是会等一会。
    [dictArr.rac_sequence.signal subscribeNext:^(id x) {
        // 运用RAC遍历字典，x：字典

        Item *item = [Item modelWithDict:x];
        [array addObject:item];
    }];

    // RAC高级写法:
    // map:映射的意思，目的：把原始值value映射成一个新值
    // array: 把集合转换成数组
    // 底层实现：当信号被订阅，会遍历集合中的原始值，映射成新值，并且保存到新的数组里。
    NSArray *flags = [[dictArr.rac_sequence map:^id(id value) {

        return [Item modelWithDict:value];

    }] array];

```


### 6.ReactiveCocoa开发中常见用法。

汇总
* rac_signalForSelector : 代替代理
* rac_valuesAndChangesForKeyPath: KVO
* rac_signalForControlEvents:监听事件
* rac_addObserverForName 代替通知
* rac_textSignal：监听文本框文字改变
* rac_liftSelector:withSignalsFromArray:Signals:当传入的Signals(信号数组)，每一个signal都至少sendNext过一次，就会去触发第一个selector参数的方法。
*rac_liftSelector:withSignals 也是类似，它的意思是当signalA和signalB都至少sendNext过一次，接下来只要其中任意一个signal有了新的内容，相应方法就会自动被触发。



*	6.1   **rac_signalForSelector**：替代代理。

```
@interface TestDelegateView ()
@property (nonatomic,strong) UIButton *btn;

@end

@implementation TestDelegateView

- (instancetype)initWithFrame:(CGRect)frame {
    if (self = [super initWithFrame:frame]) {
        [self addSubview:self.btn];
        self.btn.frame = CGRectMake(0, 0, 300, 50);
    }
    return self;
}

- (UIButton *)btn {
    if (!_btn) {
        _btn = [[UIButton alloc] init];
        [_btn addTarget:self action:@selector(btnClicked) forControlEvents:(UIControlEventTouchUpInside)];
    }
    return _btn;
}

- (void)btnClicked {
    
}

使用：
- (TestDelegateView *)deleView {
    if (!_deleView) {
        _deleView = [[TestDelegateView alloc] init];
        [[_deleView rac_signalForSelector:@selector(btnClicked)] subscribeNext:^(RACTuple * _Nullable x) {
            NSLog(@"@@@@@@@@");
        }];
    }
    return _deleView;
}

使用注意：
1、不暴露btnClicked方法有警告⚠️，但不会闪退

```

*	6.2   **RACSubject**：替代代理。
```
@interface WYView : UIView
@property (nonatomic, strong) RACSubject *subject;
@end

@implementation WYView
- (void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event
{
    [_subject sendNext:@"WYView"];
}
@end


// 调用
@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    WYView *aView = [WYView new];
    aView.backgroundColor = [UIColor blueColor];
    aView.frame = CGRectMake(100, 100, 200, 200);
    [self.view addSubview:aView];

    RACSubject *subject = [RACSubject subject];
    [subject subscribeNext:^(id  _Nullable x) {
        // 订阅 代码
    }];
    aView.subject = subject;
}
@end


```



*	6.3 **代替KVO :**

*	`rac_valuesAndChangesForKeyPath`：用于监听某个对象的属性改变。
使用方法：
//    self.deleView rac_valuesForKeyPath:<#(nonnull NSString *)#> observer:<#(NSObject * _Nonnull __weak)#>
//    self.deleView rac_valuesAndChangesForKeyPath:<#(nonnull NSString *)#> options:<#(NSKeyValueObservingOptions)#> observer:<#(NSObject * _Nonnull __weak)#>
```
    // 把监听redV的center属性改变转换成信号，只要值改变就会发送信号也可监听model中某个属性
    // observer:可以传入nil
    [[redV rac_valuesAndChangesForKeyPath:@"center" options:NSKeyValueObservingOptionNew observer:nil] subscribeNext:^(id x) {

        NSLog(@"%@",x);

    }];
*	
```



*	6.4 **监听事件 :**

```
[[_btn rac_signalForControlEvents:UIControlEventTouchUpInside] subscribeNext:^(id x) {
        
        NSLog(@"按钮被点击%@",x);
    }];
```

*	6.5 **代替通知 :**

```
[[[NSNotificationCenter defaultCenter] rac_addObserverForName:UIKeyboardWillShowNotification object:nil] subscribeNext:^(id x) {
        NSLog(@"键盘弹出");
    }];
```

其他使用

*	6.6 **rac_textSignal监听输入框文字改变 :**

```
[_textField.rac_textSignal subscribeNext:^(id x) {

       NSLog(@"文字改变了%@",x);
   }];

```
*	6.7 **rac_liftSelector :**相当于多线程组
当需要请求多个数据，在所有数据请求完成之后才进行更新UI或者类似的事情的时候，可以用rac_liftSelector
```
    RACSignal *request1 = [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {

        // 发送请求1
        [subscriber sendNext:@"发送请求1"];
        return nil;
    }];

    RACSignal *request2 = [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        // 发送请求2
        [subscriber sendNext:@"发送请求2"];
        return nil;
    }];

    // 请求1和请求2都完毕的时候刷新UI。
    // 使用注意：几个信号，参数一的方法就几个参数，每个参数对应信号发出的数据。
    [self rac_liftSelector:@selector(updateUIWithR1:r2:) withSignalsFromArray:@[request1,request2]];

// 更新UI
// data1是request1返回数据，data2是request2返回数据
- (void)updateUIWithR1:(id)data1 r2:(id)data2
{
    NSLog(@"更新UI%@  %@",data1,data2);
}

```


### 7.ReactiveCocoa常见宏。

7.1 `RAC(TARGET, [KEYPATH, [NIL_VALUE]])`:用于给某个对象的某个属性绑定。

`基本用法`

```
	// 只要文本框文字改变，就会修改label的文字
    RAC(self.labelView,text) = _textField.rac_textSignal;
同
//    [self.textField.rac_textSignal subscribeNext:^(id x) {

//        self.label.text = x;

//    }];

作者：NextStepPeng
链接：https://www.jianshu.com/p/6ce364bfb634
来源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。
```

7.2 `RACObserve(self, title) `:监听某个对象的某个属性,返回的是信号。

`基本用法`

```
[RACObserve(self.view, center) subscribeNext:^(id x) {

        NSLog(@"%@",x);
    }];

```

7.3  `@weakify(Obj)和@strongify(Obj)`,一般两个都是配套使用,解决循环引用问题.

7.4 `RACTuplePack`：把数据包装成RACTuple（元组类）

`基本用法`
```
	// 把参数中的数据包装成元组
    RACTuple *tuple = RACTuplePack(@10,@20);
```


7.5 `RACTupleUnpack`：把RACTuple（元组类）解包成对应的数据。

`基本用法`
```
	// 把参数中的数据包装成元组
    RACTuple *tuple = RACTuplePack(@"jhf",@20);

    // 解包元组，会把元组的值，按顺序给参数里面的变量赋值
    // name = @"jhf" age = @20
    RACTupleUnpack(NSString *name,NSNumber *age) = tuple;
```

7.6  `RACChannelTo`：用于双向绑定的一个终端
注意只能完成基于kvo的相互绑定
如果是是UITextView或者UITextView就不能实现双向绑定
```
     RACChannelTo(self, name) = RACChannelTo(self.model, name);
// 这是一个双向绑定，self.name和self.model.name任何一个改变，另外一个也会改变。第三个参数是默认值，出现nil就用这个来代替。有了它，model和ViewModel就可以双向同步。

```


### 8.ReactiveCocoa常见操作方法。

* flattenMap map 用于把源信号内容映射成新的内容。
* concat 组合 按一定顺序拼接信号，当多个信号发出的时候，有顺序的接收信号
* then 用于连接两个信号，当第一个信号完成，才会连接then返回的信号。
* merge 把多个信号合并为一个信号，任何一个信号有新值的时候就会调用
* zipWith 把两个信号压缩成一个信号，只有当两个信号同时发出信号内容时，并且把两个信号的内容合并成一个元组，才会触发压缩流的next事件。
* combineLatest:将多个信号合并起来，并且拿到各个信号的最新的值,必须每个合并的signal至少都有过一次sendNext，才会触发合并的信号。combineLatest后面跟的信号集合中，每个信号都有值之后就会第一次触发，之后，任意一个信号有了新值就会触发。
* reduce聚合:用于信号发出的内容是元组，把信号发出元组的值聚合成一个值
* filter:过滤信号，使用它可以获取满足条件的信号.
* ignore:忽略完某些值的信号.
* distinctUntilChanged:当上一次的值和当前的值有明显的变化就会发出信号，否则会被忽略掉。
* take:从开始一共取N次的信号
* takeLast:取最后N次的信号,前提条件，订阅者必须调用完成，因为只有完成，就知道总共有多少信号.
* takeUntil:(RACSignal *):获取信号直到某个信号执行完成
* skip:(NSUInteger):跳过几个信号,不接受。
* switchToLatest:用于signalOfSignals（信号的信号），有时候信号也会发出信号，会在signalOfSignals中，获取signalOfSignals发送的最新信号。
* doNext: 执行Next之前，会先执行这个Block
* doCompleted: 执行sendCompleted之前，会先执行这个Block
* timeout：超时，可以让一个信号在一定的时间后，自动报错。
* interval 定时：每隔一段时间发出信号
* delay 延迟发送next。
* retry重试 ：只要失败，就会重新执行创建信号中的block,直到成功.
* replay重放：当一个信号被多次订阅,反复播放内容
* throttle节流:当某个信号发送比较频繁时，可以使用节流，在某一段时间不发送信号内容，过了一段时间获取信号的最新内容发出。

```
**     1.map 把源信号的值映射成一个新的值**
    RACSubject *mapSignal = [RACSubject subject];
    [[mapSignal map:^id _Nullable(id  _Nullable value) {
        return [NSString stringWithFormat:@"map：%@",value];
    }] subscribeNext:^(id  _Nullable x) {
        NSLog(@"map:%@",x);
    }];
    [mapSignal sendNext:@"abc"];
    
    
**     2.filtermap**
    RACSubject *signalOfsignals = [RACSubject subject];
    RACSubject *signal = [RACSubject subject];

    [[signalOfsignals flattenMap:^__kindof RACSignal * _Nullable(id  _Nullable value) {
        return value;
    }] subscribeNext:^(id x) {
            // 只有signalOfsignals的signal发出信号才会调用
            NSLog(@"%@aaa",x); // 1
    }];
    
    // 信号的信号发送信号
    [signalOfsignals sendNext:signal];
    // 信号发送内容
    [signal sendNext:@1];

    * FlatternMap和Map的区别
    * 1.FlatternMap中的Block返回信号。
    * 2.Map中的Block返回对象。
    * 3.开发中，如果信号发出的值不是信号，映射一般使用Map
    * 4.开发中，如果信号发出的值是信号，映射一般使用FlatternMap

** 3.concat**
    RACSignal *signalA = [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        [subscriber sendNext:@1];
        [subscriber sendCompleted];
        return nil;
    }];
    
    RACSignal *signalB = [RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        [subscriber sendNext:@2];
        return nil;
    }];
    
    // 把signalA拼接到signalB后，signalA发送完成，signalB才会被激活
    [[signalA concat:signalB] subscribeNext:^(id  _Nullable x) {
        
    }];
    
    *  注意：
    订阅拼接的信号，不需要单独订阅signalA，signalB,内部会自动订阅。第一个信号必须发送完成，第二个信号才会被激活


    // 4. then
  // 功能和const相似
    [[signal then:^RACSignal * _Nonnull{
        return signalB;
    }] subscribeNext:^(id  _Nullable x) {
        
    }];

    // 5. merge
    [[signalA merge:signalB] subscribeNext:^(id  _Nullable x) {
        // 任意一个信号发送内容都会来这个block
    }];

    // 6.zipWith
    // 压缩成一个信号
    // zipWith:当一个界面多个请求的时候,要等所有请求完成才能更新UI
    // zipWith:等所有信号都发送内容的时候才会调用
    RACSignal *zipSignal = [[signalA zipWith:signalB] subscribeNext:^(id  _Nullable x) {
        
    }];

// 7.combineLatest,reduce
    RACSignal *comineSiganl = [RACSignal combineLatest:@[self.textField.rac_textSignal,self.passwordtextField.rac_textSignal] reduce:^id(NSString *account,NSString *pwd){
        // block:只要源信号发送内容就会调用,组合成新一个值
        NSLog(@"%@ %@",account,pwd);
        // 聚合的值就是组合信号的内容
        
        return @(account.length && pwd.length);
    }];
    
    // 订阅组合信号
    //    [comineSiganl subscribeNext:^(id x) {
    //        _loginBtn.enabled = [x boolValue];
    //    }];
    
    RAC(self.loginBtn,enabled) = comineSiganl;


    // 8.filter
    NSArray *tempArr = [self.testArray.rac_sequence filter:^BOOL(NSString *value) {
        return value.integerValue > 4;
    }];
    
    [[RACObserve(self, mutableArray) filter:^BOOL(NSMutableArray *value) {
        return value.count > 3;
    }] subscribeNext:^(id  _Nullable x) {
        
    }];

    [[self.textField.rac_textSignal filter:^BOOL(NSString * _Nullable value) {
        // 只有当输入字数大于3的时候才触发
        return value.length > 3;
    }] subscribeNext:^(NSString * _Nullable x) {
        
    }];

    // ignore:忽略一些值
    //    注意，这里忽略的既可以是地址相同的对象，也可以是- isEqual:结果相同的值，也就是说自己写的Model对象可以通过重写- isEqual:方法来使- ignore:生效。
    [[self.textField.rac_textSignal ignore:@"3a"] subscribeNext:^(NSString * _Nullable x) {
        
    }];
    
    // ignoreValues:忽略所有的值
    RACSubject *subject = [RACSubject subject];
    // 2.忽略一些
    RACSignal *ignoreSignal = [subject ignoreValues];
    // 3.订阅信号
    [ignoreSignal subscribeNext:^(id x) {
        NSLog(@"%@",x);
    }];
    
    // 4.发送数据
    [subject sendNext:@"13"];
    [subject sendNext:@"2"];
    [subject sendNext:@"44"];
//    这个比较极端，忽略所有值，只关心Signal结束，也就是只取Comletion和Error两个消息，中间所有值都丢弃。
//    注意，这个操作应该出现在Signal有终止条件的的情况下，如rac_textSignal这样除dealloc外没有终止条件的Signal上就不太可能用到。

    // distinctUntilChanged
//    当上一次的值和当前的值有明显的变化就会发出信号，否则会被忽略掉。
    [[self.textField.rac_textSignal distinctUntilChanged] subscribeNext:^(id x) {  NSLog(@"%@",x);}];

    RACSubject *subject1 = [RACSubject subject];
    
    [[subject1 distinctUntilChanged] subscribeNext:^(id x) {
        NSLog(@"%@",x);
    }];
    
    [subject1 sendNext:@"1"];
    [subject1 sendNext:@"2"];
    [subject1 sendNext:@"2"];//不会被订阅到
    
    // take
    RACSubject *subjectTake = [RACSubject subject];
    
    RACSubject *signalTake = [RACSubject subject];
    
    // take:取前面几个值,从开始一共取N次的next值，不包括Competion和Error

    // takeLast:取后面多少个值.必须要发送完成
    // takeUntil:只要传入信号发送完成或者发送任意数据,就不能在接收源信号的内容
    [[subjectTake takeUntil:signalTake] subscribeNext:^(id x) {
        NSLog(@"%@",x);
    }];
    
    [subjectTake sendNext:@"1"];
    
    //    [signalTake sendNext:@1];
    //    [signalTake sendCompleted];
    [signalTake sendError:nil];
    
    [subjectTake sendNext:@"2"];
    [subjectTake sendNext:@"3"];


    [[subjectTake takeLast:2] subscribeNext:^(id  _Nullable x) {
        
    }];
    
    
    [[[RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        [subscriber sendNext:@"1"];
        [subscriber sendNext:@"2"];
        [subscriber sendNext:@"3"];
        [subscriber sendCompleted];
        return nil;
    }] take:2] subscribeNext:^(id x) {
        NSLog(@"only 1 and 2 will be print: %@", x);
    }];
    
//    takeUntilBlock
//    对于每个next值，运行block，当block返回YES时停止取值
    [[self.textField.rac_textSignal takeUntilBlock:^BOOL(NSString *value) {
        return [value isEqualToString:@"stop"];
    }] subscribeNext:^(NSString *value) {
    }];

//    takeWhileBlock
//    和takeUntilBlock相反  对于每个next值，block返回 YES时才取值

    
    // doNext: 执行Next之前，会先执行这个Block
    // doCompleted: 执行sendCompleted之前，会先执行这个Block
    [[[[RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        [subscriber sendNext:@1];
        [subscriber sendCompleted];
        return nil;
    }] doNext:^(id x) {
        // 执行[subscriber sendNext:@1];之前会调用这个Block
        NSLog(@"doNext");;
    }] doCompleted:^{
        // 执行[subscriber sendCompleted];之前会调用这个Block
        NSLog(@"doCompleted");;
        
    }] subscribeNext:^(id x) {
        
        NSLog(@"%@",x);
    }];
    
    // timeout
//    可以让一个信号在一定的时间后，自动报错
    RACSignal *signalTime = [[RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        [subscriber sendNext:@(88)];
        return nil;
    }] timeout:1 onScheduler:[RACScheduler currentScheduler]];
    
    [signalTime subscribeNext:^(id x) {
        
        NSLog(@"%@",x);
    } error:^(NSError *error) {
        // 1秒后会自动调用
        NSLog(@"%@",error);
    }];
    
    // interval :定时器
    [[RACSignal interval:1 onScheduler:[RACScheduler currentScheduler]] subscribeNext:^(NSDate * _Nullable x) {
        
    }];
    
    // delay
    [[signal delay:1] subscribeNext:^(id  _Nullable x) {
        
    }];
    
    // retry只要失败，就会重新执行创建信号中的block,直到成功.
    __block int i = 0;
    [[[RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        
        if (i == 10) {
            [subscriber sendNext:@1];
        } else{
            NSLog(@"接收到错误");
            [subscriber sendError:nil];
        }
        i++;
        
        return nil;
        
    }] retry] subscribeNext:^(id x) {
        
        NSLog(@"%@",x);
        
    } error:^(NSError *error) {
        
        
    }];
    
    
    // replay
    // 和RACReplaySubject功能相同
    RACSignal *replaySignal = [[RACSignal createSignal:^RACDisposable *(id<RACSubscriber> subscriber) {
        
        
        [subscriber sendNext:@1];
        [subscriber sendNext:@2];
        
        return nil;
    }] replay];
    
    [replaySignal subscribeNext:^(id x) {
        
        NSLog(@"第一个订阅者%@",x);
        
    }];
    
    [replaySignal subscribeNext:^(id x) {
        
        NSLog(@"第二个订阅者%@",x);
        
    }];
    
    // throttle
//    节流，在一定时间（1秒）内，不接收任何信号内容，过了这个时间（1秒）获取最后发送的信号内容发出。
    [[signal throttle:1] subscribeNext:^(id x) {
        
        NSLog(@"%@",x);
    }];

```
### 9.UI - Category（常用汇总）。
* 
1、rac_prepareForReuseSignal： 需要复用时用
相关UI: MKAnnotationView、UICollectionReusableView、UITableViewCell、UITableViewHeaderFooterView
```
    [[[cell.detailButton
       rac_signalForControlEvents:UIControlEventTouchUpInside]
      takeUntil:cell.rac_prepareForReuseSignal]
     subscribeNext:^(id x) {
     }];
    // takeUntil:cell.rac_prepareForReuseSignal，这个是让cell在每次重用的时候都去disposable创建的信号
    // 如果不加takeUntil:cell.rac_prepareForReuseSignal，那么每次Cell被重用时，该button都会被addTarget:selector.....
```

* 
2、rac_buttonClickedSignal：点击事件触发信号
相关UI：UIActionSheet、UIAlertView
* 
3、rac_command：button类、刷新类相关命令替换
相关UI：UIBarButtonItem、UIButton、UIRefreshControl
* 
4、rac_signalForControlEvents: control event 触发
相关UI：UIControl
* 
5、rac_gestureSignal UIGestureRecognizer 事件处理信号
相关UI：UIGestureRecognizer
* 
6、rac_imageSelectedSignal 选择图片的信号
相关UI：UIImagePickerController
* 
7、rac_textSignal
相关UI：UITextField、UITextView
* 8、可实现双向绑定的相关API

    * rac_channelForControlEvents: key: nilValue:
相关UI：UIControl类
    * rac_newDateChannelWithNilValue:
相关UI：UIDatePicker
    * rac_newSelectedSegmentIndexChannelWithNilValue:
相关UI：UISegmentedControl
    * rac_newValueChannelWithNilValue:
相关UI：UISlider、UIStepper
    * rac_newOnChannel
相关UI：UISwitch
    * rac_newTextChannel
相关UI：UITextField


### 10.Foundation - Category （常用汇总）
* 1、NSArray
    * rac_sequence 信号集合
* 2、NSData
    * rac_readContentsOfURL: options: scheduler: 比oc多出线程设置
* 3、NSDictionary
    * rac_sequence 信号集合
    * rac_keySequence key 集合
    * rac_valueSequence value 集合
* 4、NSEnumerator
    * rac_sequence 信号集合
* 5、NSFileHandle
    * rac_readInBackground 后台读取
* 6、NSIndexSet
    * rac_sequence 信号集合
* 7、NSInvocation
    * rac_setArgument: atIndex: 设置参数
    * rac_argumentAtIndex 取某个参数
    * rac_returnValue 所关联方法的返回值
* 8、NSNotificationCenter
    * rac_addObserverForName: object:注册通知
* 9、NSObject
* // takeUntil:self.rac_willDeallocSignal]
    * rac_willDeallocSignal 对象销毁时发动的信号
    * rac_description debug用
    * rac_observeKeyPath: options: observer: block:监听某个事件
    * rac_liftSelector: withSignals: 全部信号都next在执行
    * rac_signalForSelector: 代替某个方法
    * rac_signalForSelector:(SEL)selector fromProtocol:代替代理
* 9、NSOrderedSet
    * rac_sequence 信号集合
* 10、NSSet
    * rac_sequence 信号集合
* 11、NSString
    * rac_keyPathComponents 获取一个路径所有的部分
    * rac_keyPathByDeletingLastKeyPathComponent 删除路径最后一部分
    * rac_keyPathByDeletingFirstKeyPathComponent 删除路径第一部分
    * rac_sequence 信号集合 (character)
    * rac_readContentsOfURL: usedEncoding: scheduler: 比之OC多线程调用
* 12、NSURLConnection
    * rac_sendAsynchronousRequest 发起异步请求
* 13、NSUserDefaults
    * rac_channelTerminalForKey 用于双向绑定


