## Single Responsibility Principle

1. Single responsibility principle was implemented in `CoreDataManager` class that is responsible only for working with Core Data. It is the only place where Core Data was `import`ed.

2. The next example is in `NetworkManager` class that is responsible for networking. It is the only place where `URLSession` is being used.

3. And the most predictable answer is Interactor, for example, from VIPER - that is responsible for working with data.

## Open-Closed Principle

The simplest example is in creating `Endpoint`s. If you want to create new endpoint, you can add new method to the `public extension` and use it.

```swift
public extension Endpoint {

    static func random() -> Self {
        return Endpoint(path: "api/recipes/v2",
                        parameters: [("type", "public"),
                                     ("app_id", Credentials.appId),
                                     ("app_key", Credentials.apiKey),
                                     ("q", keywords.randomElement() ?? "chicken")]
        )
    }
    
    static func random(by category: String) -> Self {
        return Endpoint(path: "api/recipes/v2",
                        parameters: [("type", "public"),
                                     ("app_id", Credentials.appId),
                                     ("app_key", Credentials.apiKey),
                                     ("cuisineType", category),
                                     ("q", keywords.randomElement() ?? "chicken")]
        )
    }
}
```

## Liskov Substitution Principle

This principle was implemented between such modules as [Common](https://github.com/Common), [Discover](https://github.com/Discover) and [Search](https://github.com/Search).

The Liskov substitution principle (LSP) is a particular definition of a subtyping relation, called strong behavioral subtyping.

## Interface Segregation Principle

We have two entities in Core Data and `CoreDataManager` class. Methods for both entities will be the same (CRUD operations), but we should segregate them into two interfaces, because components should not depend on interfaces that they do not use

```swift
public protocol CDRecipeProtocol { ... }
public protocol CDStepProtocol { ... }

public final class CoreDataManager { ... }

extension CoreDataManager: CDRecipeProtocol { ... }
extension CoreDataManager: CDStepProtocol { ... }
```

## Dependency Inversion Principle

<img width="802" alt="image" src="https://user-images.githubusercontent.com/60363270/211499654-ce15548a-2537-4e83-974c-b7de13f17400.png">

Same principle [here](https://github.com/iCookbook/Networking): 

`NetworkManagerProtocol` is an abstraction over `NetworkManager` class. When we are [using](https://github.com/iCookbook/Cookbook/blob/master/Cookbook/Application/AppDIContainer.swift) network manager, we access to it via protocol:

```swift
let networkManager: NetworkManagerProtocol
```