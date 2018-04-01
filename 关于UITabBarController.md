

对导航栏 和 TabBar常常做的处理
```Objective-C
    //去除导航栏底部的一条线
    [UINavigationBar appearance].shadowImage = [UIImage new];
    //使得导航栏的背景色可以正常显示 不过她也对相应的视图控制器下的视图的y的位置有影响 影响到是否导航栏左下角开始 还是从屏幕的左上角开始
    [UINavigationBar appearance].translucent = NO;
    //设置导航栏背景色
    [UINavigationBar appearance].barTintColor = [UIColor blueColor];
    //设置导航栏标题颜色
    NSDictionary *navTitleDict = @{NSForegroundColorAttributeName:[UIColor whiteColor]};
    [[UINavigationBar appearance] setTitleTextAttributes:navTitleDict];
    //设置导航栏leftBarButtonItem rightBarButtonItem的文字颜色
    [UINavigationBar appearance].tintColor = [UIColor redColor];
    //去除TabBar的顶部的一条线
    [UITabBar appearance].shadowImage = [UIImage new];
    [UITabBar appearance].backgroundImage = [UIImage new];
    //关闭半透明 不然视图中就会透过TabBar 不过如果设置为了NO的时候 当想要隐藏TabBar的时候 TabBar的位置会是黑色的 这个应该类似于导航栏的translucent的特性 导致视图的相对参考物发生了变化
    [UITabBar appearance].translucent = NO;
    //改变TabBar背景色
    [UITabBar appearance].barTintColor = [UIColor blackColor];
    //改变TabBar文字颜色
    [UITabBar appearance].tintColor = [UIColor redColor];

```

```Objective-C
   //设置导航栏的leftBarButtonItem
   self.navigationItem.rightBarButtonItem =   [[UIBarButtonItem alloc]initWithTitle:@"右侧" style:UIBarButtonItemStyleDone target:self action:@selector(rightBarButtonItemClick:)];
```

根据多个子控制器来创建UITabBarController常用代码
```Objective-C
#pragma mark - 初始化子控制器
- (void)initTabBarControllerWithClassStringArray:(NSArray *)classStrArr titleArray:(NSArray *)titleArr normalImageStringArray:(NSArray *)normalImageStrArr selectedImageStringArray:(NSArray *)selectedImgStrArr{
    if (titleArr.count < 1) {
        return;
    }
    NSMutableArray <UINavigationController *>*viewControllersArrM = [NSMutableArray arrayWithCapacity:titleArr.count];
    
    for (NSInteger i = 0; i < titleArr.count; i ++) {
        UIViewController *vc = [NSClassFromString(classStrArr[i]) new];
        vc.title = titleArr[i];
        vc.tabBarItem.image = [UIImage imageNamed:normalImageStrArr[i]];
        vc.tabBarItem.selectedImage = [UIImage imageNamed:selectedImgStrArr[i]];
        UINavigationController *nav = [[UINavigationController alloc]initWithRootViewController:vc];
        [viewControllersArrM addObject:nav];
    }
    self.viewControllers = [viewControllersArrM copy];
}

```

UITableView底部显示不全 被TabBar遮挡
```Objective-C
    self.edgesForExtendedLayout = UIRectEdgeNone;
    self.automaticallyAdjustsScrollViewInsets = NO;
    _mainTableView.autoresizingMask = UIViewAutoresizingFlexibleWidth | UIViewAutoresizingFlexibleHeight;
```



参考网址：
[UITabBarController+UITableView底部遮盖问题](http://www.cocoachina.com/bbs/read.php?tid=249006)
[iOS 导航栏的那些事儿](https://www.jianshu.com/p/c8ffb2bdda91)