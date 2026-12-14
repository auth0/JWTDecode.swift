# Change Log

## [4.1.0](https://github.com/auth0/JWTDecode.swift/tree/4.1.0) (2026-12-14)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/4.0.0...4.1.0)

**Changed**
- chore: align minimum deployment targets and CI with Xcode 27.2 [\#405](https://github.com/auth0/JWTDecode.swift/pull/405) ([NandanPrabhu](https://github.com/NandanPrabhu))

## [4.0.0](https://github.com/auth0/JWTDecode.swift/tree/4.0.0) (2026-02-23)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/4.0.0-beta.0...4.0.0)

**Changed**
- docs: Update README for v4 and added explicit visionOS support [\#341](https://github.com/auth0/JWTDecode.swift/pull/341) ([sanchitmehtagit](https://github.com/sanchitmehtagit))

## [4.0.0-beta.0](https://github.com/auth0/JWTDecode.swift/tree/4.0.0-beta.0) (2026-02-03)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/3.3.0...4.0.0-beta.0)

**Added**
- docs: Add v4 migration guide [\#334](https://github.com/auth0/JWTDecode.swift/pull/334) ([sanchitmehta94](https://github.com/sanchitmehta94))
- feat: add data property and decode method to Claim [\#333](https://github.com/auth0/JWTDecode.swift/pull/333) ([sanchitmehta94](https://github.com/sanchitmehta94))
- feat: add full Sendable conformance to JWT types [\#329](https://github.com/auth0/JWTDecode.swift/pull/329) ([sanchitmehta94](https://github.com/sanchitmehta94))
- docs: Add Ask DeepWiki badge to README [\#308](https://github.com/auth0/JWTDecode.swift/pull/308) ([arpit-jn](https://github.com/arpit-jn))

## [3.3.0](https://github.com/auth0/JWTDecode.swift/tree/3.3.0) (2025-04-02)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/3.2.0...3.3.0)

**Added**
- Add support for expiration leeway [\#264](https://github.com/auth0/JWTDecode.swift/pull/264) ([Widcket](https://github.com/Widcket))

**Changed**
- Make `JWTDecodeError` conform to `Sendable` [\#263](https://github.com/auth0/JWTDecode.swift/pull/263) ([Widcket](https://github.com/Widcket))

## [3.2.0](https://github.com/auth0/JWTDecode.swift/tree/3.2.0) (2024-09-16)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/3.1.0...3.2.0)

**Added**
- feat: added support for visionOS platform [\#231](https://github.com/auth0/JWTDecode.swift/pull/231) ([desusai7](https://github.com/desusai7))

**Changed**
- Update Platforms Support Policy in README [\#214](https://github.com/auth0/JWTDecode.swift/pull/214) ([Widcket](https://github.com/Widcket))

## [3.2.0-beta.0](https://github.com/auth0/JWTDecode.swift/tree/3.2.0-beta.0) (2024-07-04)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/3.1.0...3.2.0-beta.0)

**Added**
- feat: added support for visionOS platform [\#231](https://github.com/auth0/JWTDecode.swift/pull/231) ([desusai7](https://github.com/desusai7))

**Changed**
- Update Platforms Support Policy in README [\#214](https://github.com/auth0/JWTDecode.swift/pull/214) ([Widcket](https://github.com/Widcket))

## [3.1.0](https://github.com/auth0/JWTDecode.swift/tree/3.1.0) (2023-06-14)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/3.0.1...3.1.0)

**Removed**
- Drop support for iOS 12, tvOS 12, macOS 10.15, watch0S < 7, and Xcode 13 [\#199](https://github.com/auth0/JWTDecode.swift/pull/199) ([Widcket](https://github.com/Widcket))

## [3.0.1](https://github.com/auth0/JWTDecode.swift/tree/3.0.1) (2023-01-24)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/3.0.0...3.0.1)

**Fixed**
- Fix conversion of boolean claim values [\#193](https://github.com/auth0/JWTDecode.swift/pull/193) ([Widcket](https://github.com/Widcket))

## [3.0.0](https://github.com/auth0/JWTDecode.swift/tree/3.0.0) (2022-07-20)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.6.3...3.0.0)

[Migration Guide](V3_MIGRATION_GUIDE.md)

**⚠️ BREAKING CHANGES**
- Rename `DecodeError` and error case [\#162](https://github.com/auth0/JWTDecode.swift/pull/162) ([Widcket](https://github.com/Widcket))
- Drop support for Objective-C [SDK-3405] [\#149](https://github.com/auth0/JWTDecode.swift/pull/149) ([Widcket](https://github.com/Widcket))
- Remove ID token validator [SDK-3395] [\#145](https://github.com/auth0/JWTDecode.swift/pull/145) ([Widcket](https://github.com/Widcket))
- Drop support for old platform versions [SDK-3386] [\#143](https://github.com/auth0/JWTDecode.swift/pull/143) ([Widcket](https://github.com/Widcket))
- Drop support for old Swift versions [SDK-3394] [\#142](https://github.com/auth0/JWTDecode.swift/pull/142) ([Widcket](https://github.com/Widcket))

**Added**
- Add subscript getter for claims [SDK-3421] [\#156](https://github.com/auth0/JWTDecode.swift/pull/156) ([Widcket](https://github.com/Widcket))

**Changed**
- Apply recommended Xcode 14 settings [\#159](https://github.com/auth0/JWTDecode.swift/pull/159) ([Widcket](https://github.com/Widcket))
- Improve display of `DecodeError` [SDK-3427] [\#158](https://github.com/auth0/JWTDecode.swift/pull/158) ([Widcket](https://github.com/Widcket))

## [3.0.0-fa](https://github.com/auth0/JWTDecode.swift/tree/3.0.0-fa) (2022-06-24)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.6.3...3.0.0-fa)

[Migration Guide](V3_MIGRATION_GUIDE.md)

**⚠️ BREAKING CHANGES**
- Rename `DecodeError` and error case [\#162](https://github.com/auth0/JWTDecode.swift/pull/162) ([Widcket](https://github.com/Widcket))
- Drop support for Objective-C [SDK-3405] [\#149](https://github.com/auth0/JWTDecode.swift/pull/149) ([Widcket](https://github.com/Widcket))
- Remove ID token validator [SDK-3395] [\#145](https://github.com/auth0/JWTDecode.swift/pull/145) ([Widcket](https://github.com/Widcket))
- Drop support for old platform versions [SDK-3386] [\#143](https://github.com/auth0/JWTDecode.swift/pull/143) ([Widcket](https://github.com/Widcket))
- Drop support for old Swift versions [SDK-3394] [\#142](https://github.com/auth0/JWTDecode.swift/pull/142) ([Widcket](https://github.com/Widcket))

**Added**
- Add subscript getter for claims [SDK-3421] [\#156](https://github.com/auth0/JWTDecode.swift/pull/156) ([Widcket](https://github.com/Widcket))

**Changed**
- Apply recommended Xcode 14 settings [\#159](https://github.com/auth0/JWTDecode.swift/pull/159) ([Widcket](https://github.com/Widcket))
- Improve display of `DecodeError` [SDK-3427] [\#158](https://github.com/auth0/JWTDecode.swift/pull/158) ([Widcket](https://github.com/Widcket))

## [2.6.3](https://github.com/auth0/JWTDecode.swift/tree/2.6.3) (2021-09-30)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.6.2...2.6.3)

**Changed**
- Updated dependencies [\#132](https://github.com/auth0/JWTDecode.swift/pull/132) ([Widcket](https://github.com/Widcket))

**Fixed**
- Add supported Platforms to Package.swift [\#131](https://github.com/auth0/JWTDecode.swift/pull/131) ([obrhoff](https://github.com/obrhoff))

## [2.6.2](https://github.com/auth0/JWTDecode.swift/tree/2.6.2) (2021-08-24)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.6.1...2.6.2)

**Security**
- Update Addressable to v2.8.0 [\#127](https://github.com/auth0/JWTDecode.swift/pull/127) ([Widcket](https://github.com/Widcket))

## [2.6.1](https://github.com/auth0/JWTDecode.swift/tree/2.6.1) (2021-06-07)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.6.0...2.6.1)

**Changed**
- Make test dependencies not resolve when installing with SPM [SDK-2599] [\#125](https://github.com/auth0/JWTDecode.swift/pull/125) ([Widcket](https://github.com/Widcket))

## [2.6.0](https://github.com/auth0/JWTDecode.swift/tree/2.6.0) (2021-02-02)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.5.0...2.6.0)

- Added support for boolean claims [\#121](https://github.com/auth0/JWTDecode.swift/pull/121) ([kaishin](https://github.com/kaishin))

## [2.5.0](https://github.com/auth0/JWTDecode.swift/tree/2.5.0) (2020-10-16)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.4.1...2.5.0)

**Changed**
- Updated Quick and Nimble [\#114](https://github.com/auth0/JWTDecode.swift/pull/114) ([Widcket](https://github.com/Widcket))

## [2.4.1](https://github.com/auth0/JWTDecode.swift/tree/2.4.1) (2020-01-11)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.4.0...2.4.1)

**Changed**
- Lowered tvOS deployment target to 9.0 [\#100](https://github.com/auth0/JWTDecode.swift/pull/100) ([Widcket](https://github.com/Widcket))
- Added SPM instructions to the README [\#99](https://github.com/auth0/JWTDecode.swift/pull/99) ([Widcket](https://github.com/Widcket))

## [2.4.0](https://github.com/auth0/JWTDecode.swift/tree/2.4.0) (2019-11-27)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.3.1...2.4.0)

**Added**
- Added Swift Package Manager Support [SDK-1181] [\#97](https://github.com/auth0/JWTDecode.swift/pull/97) ([Widcket](https://github.com/Widcket))
- Added watchOS support [\#91](https://github.com/auth0/JWTDecode.swift/pull/91) ([jklp](https://github.com/jklp))

## [2.3.1](https://github.com/auth0/JWTDecode.swift/tree/2.3.1) (2019-09-24)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.3.0...2.3.1)

**Added**
- Multiple Swift version support in CocoaPods [\#94](https://github.com/auth0/JWTDecode.swift/pull/94) ([ericbuehl](https://github.com/ericbuehl))

## [2.3.0](https://github.com/auth0/JWTDecode.swift/tree/2.3.0) (2019-05-06)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.2.0...2.3.0)

**Added**
- Added Swift 5 / Xcode 10.2 support [\#88](https://github.com/auth0/JWTDecode.swift/pull/88) ([cocojoe](https://github.com/cocojoe))

## [2.2.0](https://github.com/auth0/JWTDecode.swift/tree/2.2.0) (2018-12-17)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.1.1...2.2.0)

**Added**
- Added latest release management [\#80](https://github.com/auth0/JWTDecode.swift/pull/80) ([cocojoe](https://github.com/cocojoe))
- Added ID Token Claims Validation  [\#78](https://github.com/auth0/JWTDecode.swift/pull/78) ([cocojoe](https://github.com/cocojoe))
- Added Multi Swift Version CI [\#74](https://github.com/auth0/JWTDecode.swift/pull/74) ([cocojoe](https://github.com/cocojoe))
- Added rawValue accessor for Claims [\#69](https://github.com/auth0/JWTDecode.swift/pull/69) ([cocojoe](https://github.com/cocojoe))

**Changed**
- Update Xcode 9.3, Added CI 2.0 [\#66](https://github.com/auth0/JWTDecode.swift/pull/66) ([cocojoe](https://github.com/cocojoe))

## [2.1.1](https://github.com/auth0/JWTDecode.swift/tree/2.1.1) (2017-10-03)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.1.0...2.1.1)

**Added**
- Added @objc attributes [\#54](https://github.com/auth0/JWTDecode.swift/pull/54) ([narlei](https://github.com/narlei))

## [2.1.0](https://github.com/auth0/JWTDecode.swift/tree/2.1.0) (2017-09-27)
[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/2.0.0...2.1.0)

**Added**
- Added Xcode 9 / Swift 3.2 Support [\#50](https://github.com/auth0/JWTDecode.swift/pull/50) ([cocojoe](https://github.com/cocojoe))

## [2.0.0](https://github.com/auth0/JWTDecode.swift/tree/2.0.0) (2016-09-14)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/1.2.0...2.0.0)

Support for Xcode 8 & Swift 3.

Following Swift API Guidelines, all functions and methods requires a parameter label. 

So now to decode a token

```swift
try JWTDecode.decode(jwt: "token")
```

Also now JWTDecode errors conforms the protocol LocalizableError

```
public enum DecodeError: LocalizedError {
    case invalidBase64Url(String)
    case invalidJSON(String)
    case invalidPartCount(String, Int)

    public var localizedDescription: String {
        switch self {
        case .invalidJSON(let value):
            return NSLocalizedString("Malformed jwt token, failed to parse JSON value from base64Url \(value)", comment: "Invalid JSON value inside base64Url")
        case .invalidPartCount(let jwt, let parts):
            return NSLocalizedString("Malformed jwt token \(jwt) has \(parts) parts when it should have 3 parts", comment: "Invalid amount of jwt parts")
        case .invalidBase64Url(let value):
            return NSLocalizedString("Malformed jwt token, failed to decode base64Url value \(value)", comment: "Invalid JWT token base64Url value")
        }
    }
}
```

## [1.2.0](https://github.com/auth0/JWTDecode.swift/tree/1.2.0) (2016-09-13)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/1.1.0...1.2.0)

Support for Xcode 8 & Swift 2.3.

## [1.1.0](https://github.com/auth0/JWTDecode.swift/tree/1.1.0) (2016-08-17)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/1.0.0...1.1.0)

**Changed:**

- Rework how claims are decoded [\#35](https://github.com/auth0/JWTDecode.swift/pull/35) ([hzalaz](https://github.com/hzalaz))
- Add expired method to A0JWT [\#25](https://github.com/auth0/JWTDecode.swift/pull/25) ([wkoszek](https://github.com/wkoszek))
- Require only App Extension Safe API (in iOS) [\#20](https://github.com/auth0/JWTDecode.swift/pull/20) ([hzalaz](https://github.com/hzalaz))

**Added:**

- Swift 2.3 [\#34](https://github.com/auth0/JWTDecode.swift/pull/34) ([hzalaz](https://github.com/hzalaz))
- Return JWT string representation [\#19](https://github.com/auth0/JWTDecode.swift/pull/19) ([hzalaz](https://github.com/hzalaz))
- Add tvOS Support [\#33](https://github.com/auth0/JWTDecode.swift/pull/33) ([adolfo](https://github.com/adolfo))

**Deprecated:**

To provide a better experience while dealing with claims and converting their values to Swift types, we deprecated the following method to retrive JWT claims

```swift
public func claim<T>(name: String) -> T?
```

In favor of the following method to retrieve the claim

```swift
let claim = jwt.claim(name: "claim_name")
```

and then you can try converting it's value to the proper type like

```swift
if let email = claim.string {
    print("JWT had email \(email)")
}
```

The supported conversions are:

```swift
var string: String?
var integer: Int?
var double: Double?
var date: NSDate?
var array: [String]?
```

## [1.0.0](https://github.com/auth0/JWTDecode.swift/tree/1.0.0) (2015-09-16)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/0.3.2...1.0.0)

**Fixed bugs:**

- Can this target 8.0 instead of 8.3? [\#10](https://github.com/auth0/JWTDecode.swift/issues/10)

**Merged pull requests:**

- Swift 2.0 [\#12](https://github.com/auth0/JWTDecode.swift/pull/12) ([hzalaz](https://github.com/hzalaz))

## [0.3.2](https://github.com/auth0/JWTDecode.swift/tree/0.3.2) (2015-08-21)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/0.3.1...0.3.2)

## [0.3.1](https://github.com/auth0/JWTDecode.swift/tree/0.3.1) (2015-07-25)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/0.3.0...0.3.1)

**Closed issues:**

- Failing to install via carthage [\#6](https://github.com/auth0/JWTDecode.swift/issues/6)

**Merged pull requests:**

- Carthage with submodules [\#8](https://github.com/auth0/JWTDecode.swift/pull/8) ([hzalaz](https://github.com/hzalaz))

- Build test only when running tests [\#7](https://github.com/auth0/JWTDecode.swift/pull/7) ([hzalaz](https://github.com/hzalaz))

## [0.3.0](https://github.com/auth0/JWTDecode.swift/tree/0.3.0) (2015-06-26)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/0.2.2...0.3.0)

**Merged pull requests:**

- Migrate to Swift [\#5](https://github.com/auth0/JWTDecode.swift/pull/5) ([hzalaz](https://github.com/hzalaz))

## [0.2.2](https://github.com/auth0/JWTDecode.swift/tree/0.2.2) (2015-06-26)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/0.2.1...0.2.2)

**Closed issues:**

- Issue with time of expiration. [\#3](https://github.com/auth0/JWTDecode.swift/issues/3)

## [0.2.1](https://github.com/auth0/JWTDecode.swift/tree/0.2.1) (2014-10-17)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/0.2.0...0.2.1)

**Closed issues:**

- Invalid id\_token claims part. Failed to decode base64 [\#1](https://github.com/auth0/JWTDecode.swift/issues/1)

**Merged pull requests:**

- base64 decode issue [\#2](https://github.com/auth0/JWTDecode.swift/pull/2) ([hzalaz](https://github.com/hzalaz))

## [0.2.0](https://github.com/auth0/JWTDecode.swift/tree/0.2.0) (2014-10-03)

[Full Changelog](https://github.com/auth0/JWTDecode.swift/compare/0.1.0...0.2.0)

## [0.1.0](https://github.com/auth0/JWTDecode.swift/tree/0.1.0) (2014-10-01)



\* *This Change Log was automatically generated by [github_changelog_generator](https://github.com/skywinder/Github-Changelog-Generator)*
