### PPJSONSerialization 的编写初衷

正如 [SwiftyJSON 作者所说](http://tangplin.github.io/swiftyjson/)，在Objective-C中取得JSON数据、解析得到结果是一件非常痛苦、麻烦、恶心的事情，尤其是在PHP这种弱类型的语言构建的服务端上，稍有一点差错，就可能导致客户端重大的Crash事故。

在Objective-C时代，我们使用任何Model层代码都很难完全避免这类事故的发生（总有那么一点点地方没作保护）。

在Swift时代，我们很高兴地看到苹果为我们带来了强类型的语言，她既有C++的优点，也有Objective-C的优点，同时也将两者的缺点摒弃。但是，如果不对NSJSONSerialization进行一定的封装，解释JSON的过程简直就是一场噩梦。

```swift
let jsonObject : AnyObject! = NSJSONSerialization.JSONObjectWithData(dataFromTwitter, options: NSJSONReadingOptions.MutableContainers, error: nil)
if let statusesArray = jsonObject as? NSArray{
    if let aStatus = statusesArray[0] as? NSDictionary{
        if let user = aStatus["user"] as? NSDictionary{
            if let userName = user["name"] as? NSDictionary{
                //好累，我就取个数据写了这么多。
            }
        }
    }
}
```

现在，你使用PPJSONSerialization，可以更好的处理这件事情。

```swift
// Define a Simple Struct;
// Be careful, All Struct are not support dictionary type;
// All properties must provide default value and type.
class SimpleStruct: PPJSONSerialization {
    var simpleStr = ""
    var simpleInt = 0
    var simpleBool = false
    var simpleDouble = 0.0
    var simpleArray = [0]
}

let simpleJSON = "{\"simpleStr\":\"String Value\", \"simpleInt\":1024, \"simpleBool\": true, \"simpleDouble\": 1024.00, \"simpleArray\": [1,0,2,4]}"
if let simpleObject = SimpleStruct(JSONString: simpleJSON) {
  print(simpleObject.simpleStr) // Use the JSON value as an object
}
```

### PPJSONSerialization 的实现原理