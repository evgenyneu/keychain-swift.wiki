This is how to use KeychainSwift in Objective-C apps.

1. Add [KeychainSwiftCBridge.swift](https://github.com/marketplacer/keychain-swift/blob/master/Demo/KeychainSwiftCBridge.swift) to your project and extend it to suit your needs.
1. Import swift code in your Objective-C file: `#import "YOUR_PRODUCT_MODULE_NAME-Swift.h"`
1. Use KeychainSwift in your ObjC code:

```ObjC
- (void)viewDidLoad {
    [super viewDidLoad];
 
    KeychainSwiftCBridge *keychain = [[KeychainSwiftCBridge alloc] init];
    [keychain set:@"Hello World" forKey:@"my key"];
    NSString *value = [keychain get:@"my key"];
}
```

*Note*: You might need to remove `import KeychainSwift` import from `KeychainSwiftCBridge.swift` in your project.


