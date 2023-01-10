## Single Responsibility Principle
## Open-Closed Principle
## Liskov Substitution Principle
## Interface Segregation Principle
## Dependency Inversion Principle

<img width="802" alt="image" src="https://user-images.githubusercontent.com/60363270/211499654-ce15548a-2537-4e83-974c-b7de13f17400.png">

Same principle [here](https://github.com/iCookbook/Networking): 

`NetworkManagerProtocol` is an abstraction over `NetworkManager` class. When we are [using](https://github.com/iCookbook/Cookbook/blob/master/Cookbook/Application/AppDIContainer.swift) network manager, we access to it via protocol:

```swift
let networkManager: NetworkManagerProtocol
```