# Introduction

`ObjCDynamicCoded` is a subclass of `ObjCDynamicObject` which conforms to
`NSCoding`. Not only it supports `@dynamic` property auto synthesizing, it
also understands how to encode and decode the values of its `@dynamic`
properties.

## Controlling Property Default Value

When an instance of type of `ObjCDynamicCoded` was initialized from an
archive, there might be no records about the instance in the archived
file. The framework would try to initialize by setting each property with
the its default value which is got from method
`[ObjCDynamicCoded +defaultValueForKey:]`.

You can control the default value of the property by overriding following
method:

```objc
+ (nullable id)defaultValueForKey:(NSString *)key;
```

The following example returns `NSNotFound` for the property `identifier`.

```objc
+ (nullable id)defaultValueForKey:(NSString *)key
{
    if ([key isEqualToString: @"identifier"]) {
        return @(NSNotFound);
    }
    return nil;
}
```

## Versioning

You can specify the object's version by overriding
`[ObjCDynamicCoded +version]` method.

## Lightweight Migration Mechanism

When you initialize an instance of type of `ObjCDynamicCoded`, the
`+version` method might return different value which compares to the
current binary's. `ObjCDynamicCoded` offers a lightweight migration
mechanism to do property-level migrations in this situation.

```objc
+ (BOOL)migrateValue:(id _Nullable * _Nonnull)value
              forKey:(NSString * _Nullable * _Nonnull)key
                from:(NSInteger)fromVersion
                  to:(NSInteger)toVersion
{
    if (fromVersion == 0 && toVersion == 1) {
        id oldValue = * value;
        if (oldValue != nil && [oldValue isKindOfClass: [NSString class]]) {
            NSString * newValue = @"newValue";
            * value = newValue;
            return YES;
        }
    }
    return [super migrateValue: value forKey: key from: fromVersion to: toVersion];
}
```

_The lightweight migration feature is untable. The design might be changed afterwards._
