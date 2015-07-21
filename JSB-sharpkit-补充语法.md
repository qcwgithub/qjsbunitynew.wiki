原来的js 是这样的 参考jsb里面的jsclr.js

      jsType.definition.ctor.getNativeType = function ()
    {
    if (this.__nativeType != undefined)
    {
    return this.__nativeType;
    }
    if (this._type && this._type.fullname)
    {
    this.__nativeType = this._type.fullname;
    this.__nativeType = this.__nativeType.replace("$1", "<>")
    .replace("$2", "<,>")
    .replace("$3", "<,,>")
    .replace("$4", "<,,,>");
    }
    else
    {
    this.__nativeType = "ERROR_unknowntype";
    }
    return this.__nativeType;
    }



在cs 里面写js ，发现很多是动态加上去的，要用到**.As<>**这个sharpkit操作符。

下面代码在添加在 sharpkit/sdk/   JsCompiler.cs  Compile_Phase1()



     jsType.ctor.As<MyCustom>().getNativeType = new JsNativeFunc<object>(delegate()
    {
    if (@this.As<MyCustom>().__nativeType != undefined)
    {
    return @this.As<MyCustom>().__nativeType;
    }
    
    if (@this.As<MyCustom>()._type != @null &&
    @this.As<MyCustom>()._type.As<MyCustom>().fullname != null)
    {
    @this.As<MyCustom>().__nativeType = @this.As<MyCustom>()._type.As<MyCustom>().fullname;
    
    @this.As<MyCustom>().__nativeType =
    @this.As<MyCustom>()
    .__nativeType.Replace("$1", "<>")
    .Replace("$2", "<,>")
    .Replace("$3", "<,,>")
    .Replace("$4", "<,,,>");
    }
    else
    {
    @this.As<MyCustom>().__nativeType = "ERROR_UNKONW_TYPE";
    }
    
    
    return @this.As<MyCustom>().__nativeType;
    });


-----
    [JsType(JsMode.Json)]
    internal class MyCustom
    {
    public JsNativeFunc<object> getNativeType;
    public string __nativeType;
    public object _type;
    public string fullname;
    }