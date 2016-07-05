调用例子：

    SSettingItem *raidersItem = [SSettingItem itemWithImage:@"icon_7_2" textLabel:@"开关" textLabelColor:[UIColor redColor]  swicth:NO type:SSettingItemTypeSwitch rowHeight:44];
    
    
    SSettingItem *raidersItem1 = [SSettingItem itemWithTextLabel:@"单行文本" placeholder:@"占位文字" type:SSettingItemTypeTextField rowHeight:44];
    
  
    SSettingGroup *group = [[SSettingGroup alloc] init];
    group.footerHeight = 10;
    group.headerHeight = 10;
    group.rowHeight = 60;
    group.items = @[raidersItem,raidersItem1];
    
    if (add) {
        [self.allGroups  addObject:group];
    } else {
        [self.allGroups replaceObjectAtIndex:0 withObject:group];
    }
