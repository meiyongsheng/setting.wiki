   对于广大iOS开发者来说，在使用UITabelView的时候经常容易被复杂多变的Cell而苦恼，为了解决类似于苹果设置界面的Cell”,特别封装了一套，解决复杂cell的Demo,该demo主要解决问题包含：（1）根据不同的类型需求，可以定制不同的cell;(2)可以指定不同行的cell的高度；（3）无论是cell的创建还是，cell的点击操作都无需判断是哪一行，一个opreation(block)就给予解决；(4)可以自行定制cell的头尾视图的高度和内容
   使用注意：（1）自己创建控制器，让控制器继承自SBaseSettingViewController；
            （2）SSettingGroup和SSettingItem中的内容可以自己定制；如需自行定制，请阅读懂代码之后再做相应的修改
            （3）在控制器中如需实时更新数据源，在调用时候千万不要忘记使用下面的代码
                if (add) {![](/Users/wh15113030/Desktop/A13FA2B7-0886-4BB1-8FCA-045FFDF1A7FD.png)
                    [self.allGroups  addObject:group];
                 } else {
                  [self.allGroups replaceObjectAtIndex:0 withObject:group];
                } 
            （4）如需在定制cell,在SSettingItemType枚举中，自行定制枚举类型，在- (void)setItem:(SSettingItem *)item方法下面自行根
                 据需求创建cell
