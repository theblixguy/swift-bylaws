# Contributing to Bylaws

Bylaws is open source. You can use, inspect, modify and fork the code under the [MIT licence](LICENSE).

Bug reports, feature requests, feedback and minimal reproductions are welcome through [GitHub Issues](https://github.com/theblixguy/swift-bylaws/issues).

Bylaws does not accept external pull requests, including changes to documentation. The maintainer implements all changes to retain control over the project's architecture, direction and long-term maintainability.

## Report a bug

When you [report a bug](https://github.com/theblixguy/swift-bylaws/issues/new?template=bug_report.yml), describe what happened and what you expected. Include your Bylaws version, operating system and the command or steps to reproduce the problem. If you run Bylaws through Xcode or SwiftPM, include your Xcode or Swift version too.

If a rule misses a violation or reports one where it shouldn't, include the rule and the smallest Swift example that reproduces the problem. Remove any private information before you post it.

## Request a feature

When you [request a feature](https://github.com/theblixguy/swift-bylaws/issues/new?template=feature_request.yml), describe what you're trying to do and what gets in the way. If you can't express a rule with the current API, show a Swift example that should pass and one that should fail.

## Development

You can build Bylaws on macOS 14 or later and on Linux. You'll need Swift 6.2 or later, which comes with Xcode 26 or later on macOS.

Run `swift run bylaws --help` from the repository root to try the CLI from your checkout. The SwiftPM plugins use a released executable by default on macOS and x86-64 Linux. To test the plugins with your local changes, set `BYLAWS_BUILD_PLUGIN_FROM_SOURCE=1`.

### Run the checks

CI uses [SwiftFormat 0.64.0](https://github.com/swiftformat/SwiftFormat/releases/tag/0.64.0). Other versions can format the same code differently. Run these checks from the repository root.

```sh
swiftformat --lint .
swift test
swift run bylaws lint --skip-tests
```

The last command checks the repository against the rules in [Bylaws.swift](Bylaws.swift) without running the tests a second time.
