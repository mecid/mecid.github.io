---
title: The many faces of localizable strings in Swift
layout: post
category: Architecture
image: /public/localizable-strings.png
---

Swift gives us a few ways to describe a localizable string: a plain *String*, the *String(localized:)* initializer, SwiftUI’s *LocalizedStringKey*, and Foundation’s *LocalizedStringResource*. They all look similar at the call site, but they behave very differently once your app grows into a bunch of Swift packages. This week, we will talk about the many faces of localizable strings in Swift and why we switched to *LocalizedStringResource* in my apps.

{% include friends.html %}

Let’s start with the simplest option. Almost every project I work on has a design system module with a few reusable views. Here is an empty state view that I use across different feature modules.

```swift
public struct EmptyStateView: View {
    let title: String

    public init(title: String) {
        self.title = title
    }

    public var body: some View {
        ContentUnavailableView(title, systemImage: "heart.slash")
    }
}

// Feature module
EmptyStateView(title: "noWorkouts")
EmptyStateView(title: String(localized: "noWorkouts", bundle: .module))
```

As you can see in the example above, the view accepts a plain *String*. What I don’t like about this approach is that the type says nothing about its content. Should I pass a localization key or an already localized string? SwiftUI treats a *String* variable as verbatim text, so the first call displays “noWorkouts” on the screen.

The second call works, but only because the feature module remembered to resolve the string using its own bundle. Believe me, that’s happened more often than you might think, and it usually shows up as a raw key in a screenshot from a user.

> To learn more about bundles in modular apps, take a look at my ["Microapps architecture in Swift. Resources and localization."](/2022/01/26/microapps-architecture-in-swift-resources-and-localization/) post.

The next option is the *LocalizedStringKey* type. It makes the intention clear because the value is always a key. But the key itself doesn’t know where it lives, so we have to carry the bundle around next to it.

```swift
public struct EmptyStateView: View {
    let title: LocalizedStringKey
    let bundle: Bundle?

    public init(title: LocalizedStringKey, bundle: Bundle? = nil) {
        self.title = title
        self.bundle = bundle
    }

    public var body: some View {
        ContentUnavailableView {
            Label {
                Text(title, bundle: bundle)
            } icon: {
                Image(systemName: "heart.slash")
            }
        }
    }
}
```

Here we introduce an optional *bundle* parameter, and every reusable view in the design system needs the same pair of properties. It gets worse in feature modules. All the handy SwiftUI initializers that accept *LocalizedStringKey* look up the key in the main bundle, which doesn’t contain our strings. So we can’t use them and should build a *Text* view manually every time.

```swift
struct WorkoutSettingsView: View {
    @State private var autoPause = false
    @State private var type = WorkoutType.running

    var body: some View {
        Form {
            Toggle(isOn: $autoPause) {
                Text("autoPause", bundle: .module)
            }

            Picker(selection: $type) {
                // ...
            } label: {
                Text("workoutType", bundle: .module)
            }

            Button {
                // start workout
            } label: {
                Text("startWorkout", bundle: .module)
            }
        }
        .navigationTitle(Text("settings", bundle: .module))
    }
}
```

As you can see in the example above, every toggle, picker, and button turns into a closure with a *Text* view inside. Forget the *bundle* parameter once, and you get a key on the screen again. Another issue is that *LocalizedStringKey* is a SwiftUI type. We can’t resolve it into a *String*, and we don’t want to import SwiftUI into view models, notifications, or App Intents just to describe a piece of text.

This is exactly the place where *LocalizedStringResource* shines. It is a Foundation type that contains everything needed to resolve the string later: the key, the default value, the table, the locale, and the bundle.

```swift
public struct EmptyStateView: View {
    let title: LocalizedStringResource

    public init(title: LocalizedStringResource) {
        self.title = title
    }

    public var body: some View {
        ContentUnavailableView {
            Label {
                Text(title)
            } icon: {
                Image(systemName: "heart.slash")
            }
        }
    }
}

// Feature module
EmptyStateView(
    title: LocalizedStringResource("noWorkouts", bundle: .module)
)
```

The bundle travels inside the value, so the design system view doesn’t need any extra parameters. The feature module describes the string once, and the view knows how to display it correctly. Keep in mind that we pass the bundle when we create the resource, which happens in the module that owns the translations.

Fortunately, SwiftUI accepts *LocalizedStringResource* out of the box in almost every view that has a title. *Text*, *Button*, *Toggle*, *Picker*, *Menu*, *NavigationLink*, and many others provide initializers for it. Let’s define our strings as static properties and use the shortcut initializers again.

```swift
extension LocalizedStringResource {
    static let autoPause = LocalizedStringResource("autoPause", bundle: .module)
    static let workoutType = LocalizedStringResource("workoutType", bundle: .module)
    static let startWorkout = LocalizedStringResource("startWorkout", bundle: .module)
    static let workoutSaved = LocalizedStringResource("workoutSaved", bundle: .module)
}

struct WorkoutSettingsView: View {
    @State private var autoPause = false
    @State private var type = WorkoutType.running

    var body: some View {
        Form {
            Toggle(.autoPause, isOn: $autoPause)

            Picker(.workoutType, selection: $type) {
                // ...
            }

            Button(.startWorkout) {
                // start workout
            }
        }
    }
}
```

As you can see in the example above, the view looks just like a single-module app. You don’t even need to write these extensions by hand. Xcode can generate *LocalizedStringResource* symbols from your String Catalog when you enable the *Generate String Catalog Symbols* build setting. <!-- TODO: verify that generated symbols in a Swift package resolve against the package bundle -->

There are a few more benefits that we get for free. *LocalizedStringResource* defers the lookup until we display the text or resolve it explicitly, which means we can store it in a view model without importing SwiftUI and resolve it whenever we need a *String*.

```swift
@Observable final class WorkoutViewModel {
    private(set) var message: LocalizedStringResource?

    func save() async {
        // ...
        message = .workoutSaved
    }
}

let content = UNMutableNotificationContent()
content.title = String(localized: .workoutSaved)

var resource = LocalizedStringResource.workoutSaved
resource.locale = Locale(identifier: "es")
let spanish = String(localized: resource)
```

Here we keep the message in a view model and resolve it into a *String* for a local notification using the *String(localized:)* initializer. We can also change the *locale* property before resolving, which is handy for tests and for content that we send to another process. App Intents and widgets use the same type, so the strings we define once work everywhere in the app.

Choosing the right type for localizable strings might look like a small detail, but it defines how much boilerplate your modules carry and how often a raw key sneaks into production. *LocalizedStringResource* tells exactly what it holds and where to find it, and SwiftUI understands it without any extra work. I hope you enjoy the post. Feel free to follow me on [Twitter](https://twitter.com/mecid) and ask your questions related to this post. Thanks for reading, and see you next week!
