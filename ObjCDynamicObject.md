# Introduction

`ObjCDynamicObject` automatically synthesizes all the `@dynamic`
properties.

You can just add `@dynamic` properties in Objective-C or `@NSManaged`
properties in Swift to a subclass of `ObjCDynamicObject`.

## Examples

### Objective-C

User.h

```objc
#import <Foundation/Foundation.h>
#import <ObjCDeepDynamic/ObjCDynamicObject.h>

@interface User: ObjCDynamicObject
@property (nonatomic, copy) NSString * name;
@property (nonatomic, assign) NSUInteger id;
@end
```

User.m

```objc
#import "User.h"

@implementation User
@dynamic name;
@dynamic id;
@end
```

### Swift

```swift
import ObjCDeepDynamic

class User: ObjCDynamicObject {
    @NSManaged var name: String
    @NSManaged var id: Int
}
```