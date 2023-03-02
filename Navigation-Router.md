# Stop wrestling SwiftUI Navigation
With this library you can finally have a SwiftUI Navigation as EASY as it should have been in the first place.

## Features
Here's a list of features Navigation Router has to offer:
* Simple and unified API
* Supports iOS, macOS, tvOS and watchOS
* Has async/await API
* Has completion handler API
* Supports iOS16
* Supports SwiftUI4
* Navigate to any view from any view
* Supports Dependency Injection (move data between views easily)
* Perfect for deep links
* Setup all your destinations in an enum 
* Navigate with ONLY 1 line of code
* Supports stack, .sheet and .fullScreenCover navigation
* Create a flow for ANY type of navigation
* Built on top of NavigationStack introduced in SwiftUI4
* Type-safe navigation
* Pop to root
* Pop any number of views
* Pop to an index
* Pop to nearest root
* Pop one by one
* Built in Swift 5.7 and SwiftUI 4
* [Example Xcode Project](https://github.com/rebeloper/kindaSwiftUIDemo-NavigationRouter)
* 100% Documented

## Getting started
First you want to do some setup so you can use the Navigation API effortlessly later on.

### Create destination Views

First we want to create Views that we are going to navigate to. Of course any of these Views can be used as a root.

```
import SwiftUI
import kindaSwiftUI

struct CroissantView: View {
    var body: some View {
        List {
            
        }
        .navigationTitle("🥐")
    }
}
```

```
import SwiftUI
import kindaSwiftUI

struct PizzaView: View {
    var body: some View {
        List {
            
        }
        .navigationTitle("🍕")
    }
}
```

```
import SwiftUI
import kindaSwiftUI

struct FruitView: View {

    let title: String

    var body: some View {
        List {
            
        }
        .navigationTitle(title)
    }
}
```

### Create a NavigationRouterSetup file

With NavigationRouter you create your Destinations as enums and then navigate to them in a type-safe manner. Create an enum that adheres to the `RouterDestination` protocol.

```
enum Destination: RouterDestination {
    
}
```

Next add in a `defaultView` and all your other view destinations as `case`s.

```
enum Destionation: RouterDestination {
    case defaultView
    
    case croissant
    case pizza
    case fruit(dependency: String)
}
```