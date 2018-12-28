# Welcome

Welcome to the ObjCDeepDynamic wiki!

ObjCDeepDynamic is an Objective-C/Swift framework eases the pain of
implementing a class whose properties shall be all `@dynamic` and
the class itself shall be conformed to `NSCoding`.

## Example: Dynamic Property Synthesizing

Objective-C

```objc
#import <Foundation/Foundation.h>
#import <ObjCDeepDynamic/ObjCDeepDynamic.h>

@interface Config: ObjCDynamicObject
@property (nonatomic, copy) NSString configName;
@property (nonatomic, assign) NSUInteger temperature;
@end

@implementation Config
@dynamic temperature
@end
```

Swift

```swift
import ObjCDeepDynamic

class Config: ObjCDynamicObject {
    @NSManaged var configName: String
    @NSManaged var temperature: Int
}
```

## Example: Dynamic Property Synthesizing and NSCoding Auto Implementing

Objective-C

```objc
#import <Foundation/Foundation.h>
#import <ObjCDeepDynamic/ObjCDeepDynamic.h>

@interface Config: ObjCDynamicCoded
@property (nonatomic, copy) NSString configName;
@property (nonatomic, assign) NSUInteger temperature;
@end

@implementation Config
@dynamic temperature
@end
```

Swift

```swift
import ObjCDeepDynamic

class Config: ObjCDynamicCoded {
    @NSManaged var configName: String
    @NSManaged var temperature: Int
}
```

## Table of Content

### Out-of-Box Features

- [[ObjCDynamicObject|ObjCDynamicObject]]
- [[ObjCDynamicCoded|ObjCDynamicCoded]]

### Advanced Features

- [[Enrich Auto Synthesizable @dynamic Property Types|Enrich-Auto-Synthesizable-@dynamic-Property-Types]]
- [[Custom Class Dynamic Property Auto Synthesizing|Custom-Class-Dynamic-Property-Auto-Synthesizing]]
