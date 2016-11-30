Welcome to the oc-JS wiki!
第一次 wiki 不足之处多多谅解  
以后后台或者pc端写好的JS 想再实现一次客户端 客户端就没有必要把所有方法再分别用安卓和ios实现一遍了
这里主要用到jscore这个框架

前提是js文件完整  有接口

    
    JSContext *context = [[JSContext alloc] init];

    NSString *str = [[NSString alloc] initWithContentsOfFile:[[NSBundle mainBundle] pathForResource:@"SRSA" ofType:@"JS" ] encoding:NSUTF8StringEncoding error:nil];
    
    [context evaluateScript:str];

//js接口里面要传的参数 用数组装着
    NSArray *arr = [[NSArray alloc] initWithObjects:servertime,nonce,pwdTf.text, nil];
    //在js里面找到GetRSA方法
    JSValue *func = context[@"GetRSA"];
//转成字符串
    NSString *string = [[func callWithArguments:arr] toString];

最后js里处理完返回的string 拿到结果啦
    return string;
