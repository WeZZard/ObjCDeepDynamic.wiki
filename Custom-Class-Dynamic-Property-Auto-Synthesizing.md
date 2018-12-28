# Introduction

By conforming to `ObjCDynamicPropertySynthesizing`, you can get your class
to be able to synthesizing `@dynamic` property automatically.

## Examples

### Objective-C

```objc
#import <ObjCDeepDynamic/ObjCDeepDynamic.h>

@interface User : NSObject<ObjCDynamicPropertySynthesizing> {
    NSMutableDictionary<NSString *, id> * _storage;
}
@property (nonatomic, weak) User * __nullable manager;
@property (nonatomic, strong) NSArray<User *> * __nullable managedUsers;
@property (nonatomic, copy) NSString * name;

@property (nonatomic, assign) NSUInteger userId;

@property (nonatomic, assign) BOOL isActive;

@property (nonatomic, assign) NSRange workingRange;
@end
```

```objc
@implementation User : NSObject<ObjCDynamicPropertySynthesizing>
@dynamic managingUser;
@dynamic managedUsers;
@dynamic name;
@dynamic userId;
@dynamic isActive;
@dynamic workingRange;
@end

- (NSMutableDictionary<NSString *,id> *)storage {
    if (_storage == nil) {
        _storage = [[NSMutableDictionary alloc] init];
    }
    return _storage;
}

- (void)setPrimitiveValue:(nullable id)primitiveValue forKey:(NSString *)key
{
    self.storage[key] = primitiveValue;
}

- (nullable id)primitiveValueForKey:(NSString *)key {
    return self.storage[key];
}
```

### Swift

```swift
import Foundation
import ObjCDeepDynamic

@objc
class User: NSObject, ObjCDynamicPropertySynthesizing {
    @NSManaged
    weak var manager: User?

    @NSManaged
    var managedUsers: [User]?

    @NSManaged
    var name: String!

    @NSManaged
    var userId: Int

    @NSManaged
    var isActive: Bool

    @NSManaged
    var workingRange: NSRange

    var _storage: [String : Any] = [:]

    func setPrimitiveValue(_ primitiveValue: Any?, forKey key: String) {
        _storage[key] = primitiveValue
    }

    func primitiveValue(forKey key: String) -> Any? {
        return _storage[key]
    }
}
```
