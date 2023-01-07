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