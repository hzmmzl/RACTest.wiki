### 1、cell的复用问题
> 在cell里面创建的信号加上takeUntil:cell.rac_prepareForReuseSignal，作用是当someSignal sendNext时，当前的signal就sendCompleted
这个是让cell在每次重用的时候都去disposable创建的信号。
如果不加takeUntil:cell.rac_prepareForReuseSignal，那么每次Cell被重用时，都会执行一次相应操作


```
- (UITableViewCell *)tableView:(nonnull UITableView *)tableView cellForRowAtIndexPath:(nonnull NSIndexPath *)indexPath {
    UITableViewCell * cell = [tableView dequeueReusableCellWithIdentifier:@"TableViewCellID"];
    @weakify(self);
    [[RACObserve(cell.textLabel, text) takeUntil:cell.rac_prepareForReuseSignal] subscribeNext:^(id x) {
        @strongify(self);
        NSLog(@"%@", self);
    }];
    return cell;
}

常见用法：
[[[cell.detailButton 
   rac_signalForControlEvents:UIControlEventTouchUpInside] 
   takeUntil:cell.rac_prepareForReuseSignal] 
   subscribeNext:^(id x) { 
      // generate and push ViewController 
}]; 

```

### 2、对数组的观察

> 如果数据源是可变集合时候，不可以subscribe NSMutableArray.rac_sequence.signal，这样每次有新的object或旧的object被移除时都能知道，UITableViewController就可以根据dataSource的变化，来reloadData。但很可惜这样不行，因为RAC是基于KVO的，而NSMutableArray并不会在调用addObject或removeObject时发送通知，所以不可行。不过可以使用NSArray作为UITableView的dataSource，只要dataSource有变动就换成新的Array，这样就可以了。

### 3、信号发送完毕时一定要 [subscribe sendComplete];否则第二次将不会执行，当一个signal被一个subscriber subscribe后，这个subscriber被sendComplete或sendError时，或者手动调用[disposable dispose]才会被移除。


### 4、rac_willDeallocSignal不会sendNext，只会sendComplete

### 5、多次订阅问题
https://www.jianshu.com/p/ea267152995b

### 6、循环引用问题
由于rac采用block，因此处理不好极容易出现循环引用

来自：
https://www.jianshu.com/p/c3b4d2906faf

