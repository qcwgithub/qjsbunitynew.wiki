如何在jsb利用反射 set /get  field 


目前版本JSB不支持field类型的导出，也不支持field 的反射 所有方法，

因此，要考虑补充支持 

思路，用手写js支持sharpkit 没有实现的方法，再在sharpkit 里面写对应的接口类

看下面实现的方法，这个方法在cs用cs编译 XMLHaxe。cs，编译到js用到下面的js XMLHaxe.hx.
   
    using System;
    using UnityEngine;
    using System.Collections;
    using SharpKit.JavaScript;
    
    //js接口类文件
    [JsType(JsMode.Prototype, Name = "XMLHaxe", Export = false)]
    public static class XMLHaxe
    {
    public static Type GetFieldType(this Type getType, string field)
    {
    return getType.GetField(field).FieldType;
    }
    
    
    public static object GetFieldValue(this Type getType, string field, object obj)
    {
    return getType.GetField(field).GetValue(obj);
    }
    
    public static void SetValue(this Type getType, string field, object obj, object value)
    {
    getType.GetField(field).SetValue(obj, value);
    }
    }




haxe  实现接口
  
     @:keep @:expose class XMLHaxe {
    	
    	
    	var xml:Xml;
    	var fast:Fast;
    
    @:keep	public function new() {
    		
    	
    	   	
    	}
    	
    	
      @:keep	public static function SetValue(type:CsType, field:String,obj:Dynamic,value:Dynamic):Void {
    			
    			
    			
    			
    			obj.setField(field, value);
    			
    		}
    		
       @:keep	public static function GetFieldValue(type:CsType, field:String,obj:Dynamic):Dynamic {
    				
    				
    				  
    				return obj.field(field);
    				
    			}
    	
    	@:keep	public static function GetFieldType(type:CsType,field:String):Dynamic {
    	  
    		
    		  
    		
    		  
    		 
    		  
    	var rtti=	 Rtti.getRtti(Type.resolveClass(type._Name+"Haxe"));
    		 
    		 
    	
    		  for (i in rtti.fields) {
    	  
    	  
    	  if (i.name == field) {
    		  
    		
    		
    		
    		
    		   if (i.type.toString() == "Int") {
    			  
    			   	  
    			
    			  
    			  return untyped __js__("  Typeof(JsCompiler.Types['System.Int32'].ctor)");
    		   }
    			  
    		 
    	  }
    		  }
    		  return null;
    	}
    	
    	
    	
    	
    }


到现在基本完成，但还要额外一步，需要手动添加要获取field 类型的类

cs 原来的类
    [JsType(JsMode.Clr,"../../../StreamingAssets/JavaScript/SharpKitGenerated/JSBinding/Samples/Xml/LimitDayNum.javascript")]
    public class LimitDayNum : IShopLime
    {
    public int Count;
    }


对应的haxe 类

     @:rtti @:extern  class  LimitDayNumHaxe {
    
    	public var Count:Int;
    }

本文结束
