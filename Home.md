# 功能说明：
该base是利用runtime动态归档，具体使用流程
1. 导入YHCodeBase文件
2. 继承YHCodeBase@interface Text : YHCodeBase
3. 初始化对象并且赋值保存
`Text *t = [[Text alloc]init];
    t.name = @"1";
    t.name2 = @"2";
    t.name3 = @"3";
    [t save:t WithFileName:@"11.11"];`
4. 读取
 Text *t  = [Text readfileName:@"11.11"];
    NSLog(@"%@,%@,%@",t.name3,t.name1,t.name);