The architecture of the application mainly consists of two aspects:

- VIPER
- Modularity

# VIPER

Classic architectural pattern

As a file generator I used my scripts. Check [this](https://github.com/htmlprogrammist/Xcode-Templates) out, if you want

<img width="752" alt="image" src="https://user-images.githubusercontent.com/60363270/211142956-2a3cb173-4800-40e2-9d3e-ee6af5683b89.png">

# Modularity

The project has a modular architecture. CocoaPods is responsible for managing the modules

## CocoaPods

CocoaPods was chosen for several reasons:

* For reuse in other projects. CocoaPods will allow you to make a separate framework and put it in a private repository. Next, using CocoaPods is quite simple, you just need to correctly set the pod name and the correct specification repository or a link to a private git.
* CocoaPods does everything by itself. For example, logins and imports. And at the same time, it correctly integrates the framework into the workspace. But this does not eliminate the need to disable the signature of the subproject with the developer's certificate.
* Reducing build time. We created several targets for each module and when working with this module, we used only the target that was needed
* It is used in Gazprombank

<img width="1419" alt="image" src="https://user-images.githubusercontent.com/60363270/211498587-4d157d95-d4c7-4939-9851-c8ddca100a35.png">

All modules were created via the `pod lib create <Name>` command.

## Git Submodules

For containing modules inside one giant git repo, we used git submodules.

Check out documentation of it [here](https://git-scm.herokuapp.com/book/en/v2/Git-Tools-Submodules)
