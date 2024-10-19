## Usage

### Registering Dependencies

You can register dependencies using singleton or transient scopes.

#### Registering a Singleton

```swift
AppContainer.register(Service.self, scope: .singleton) {
    MyService()
}
