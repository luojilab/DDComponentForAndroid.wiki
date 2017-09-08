组件化是一个和业务比较紧密的技术，源码中为了让大家更方便理解和使用，做了一个简化处理。建议在使用前运行demo，体验一下这个方案的便利之处，然后fork到自己的仓库，根据自己的业务实际修改源码。

源码中添加了很详细的注释，如果有不清楚的可以参考文章[Android彻底组件化demo发布](http://www.jianshu.com/p/59822a7b2fad)。

## 更改为公司maven库

   - 目前组件化的编译脚本是通过一个com.dd.comgradle提供的，现在这个插件发布在本地的repo文件夹中，真正使用的使用请发布到自己公司的maven库
  - 组件开发完成后发布aar到公共仓库，在demo中这个仓库用componentrelease的文件夹代替，这里同样需要换成本地的maven库

## 修改包名

使用字节码自动插入的方式来注册插件的模式下，在遍历class文件查找IApplicationLike子类时，demo中暂时写的是类名是com.mrzhang.component.componentlib.applicationlike，如果你修改了这个类的包名，请修改为自己的包名。
```
try {
    for (CtClass ctClassInter : ctClass.getInterfaces()) {
        if ("com.mrzhang.component.componentlib.applicationlike.IApplicationLike".
                equals(ctClassInter.name)) {
            return true;
        }
    }
} catch (Exception e) {
    println "class not found exception class name:  " + ctClass.getName()
}

```

## 修改打包配置

目前只能识别assemble和resguard（微信的资源混淆）两种打包命令，如果你使用install或者其他自定义的打包任务，请添加更多的命令。
```
private AssembleTask getTaskInfo(List<String> taskNames) {
    AssembleTask assembleTask = new AssembleTask();
    for (String task : taskNames) {
        if (task.toUpperCase().contains("ASSEMBLE") 
                || task.toUpperCase().contains("RESGUARD")) {
            if (task.toUpperCase().contains("DEBUG")) {
                assembleTask.isDebug = true;
            }
            assembleTask.isAssemble = true;
            String[] strs = task.split(":")
            assembleTask.modules.add(strs.length > 1 ? strs[strs.length - 2] : "all");
            break;
        }
    }
    return assembleTask
}
```
