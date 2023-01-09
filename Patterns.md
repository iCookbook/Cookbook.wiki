# Coordinator

An object responsible for setting the project up:

- Tab bar
- Onboarding

### `func start()`

This method setup tab bar controller with 3 modules and set root view controller for the `UIWindow`

In addition to it, it opens [Onboarding](https://github.com/iCookbook/Onboarding) module, if user has not onboarded yet.

### `func openOnboarding()`

Assembles "Onboarding" module, if it was called from `start` method, described above

It also conforms to `OnboardingModuleOutput` protocol to dismiss "Onboarding" module when it will be the time

```swift
extension AppCoordinator: OnboardingModuleOutput {
    
    func onboardingModuleDidFinish() {
        tabBarController.presentedViewController?.dismiss(animated: true)
    }
}
```

## Private Methods

### Creating `UINavigationController`

```swift
func createNavController(viewController: UIViewController, itemName: String, itemImage: UIImage?) -> UINavigationController
```

Creates `UINavigationController` instance with provided data. 

`itemName` and `itemImage` properties will be set up as `UITabBarItem`

# DI Containter

Class responsible setting up dependencies of the application.

## Init

It has private init with 2 types of services and static methods, initializing itself.

### Declaration

```swift
private init(networkManager: NetworkManagerProtocol, coreDataManager: CoreDataManagerProtocol)
```

## Methods

### `makeDefault()`

Method that creates default application DI container.

#### Declaration

```swift
static func makeDefault() -> AppDIContainer
```

**Returns**: App DI containter with default services' settings

## Properties

### `coreDataManager`

Core Data Manager. It is responsible for all operations connected with persistance.

#### Declaration

```swift
let coreDataManager: CoreDataManagerProtocol
```

### `networkManager`

Network Manager. It is responsible for all network requests of this app.

#### Declaration

```swift
let networkManager: NetworkManagerProtocol
```
