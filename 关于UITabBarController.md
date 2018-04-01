

对导航栏 和 TabBar常常做的处理
```Objective-C
[UINavigationBar appearance].shadowImage = [UIImage new];
[UINavigationBar appearance].translucent = NO;

[UITabBar appearance].shadowImage = [UIImage new];
[UITabBar appearance].backgroundImage = [UIImage new];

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