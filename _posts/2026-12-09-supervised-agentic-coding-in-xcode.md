---
title: Supervised agentic coding in Xcode
layout: post
category: Meta
image: /public/agentic-coding.jpg
---

Agentic coding has become a part of our daily work. Agents are fast, but letting them build a whole feature alone rarely gives me the result I want. This week, we will talk about supervised agentic coding, where the developer reviews every step the agent takes.

{% include friends.html %}

What do I mean by supervised? An agent in Xcode can read the project, write code, render previews, run tests, and edit String Catalogs using the tools Xcode exposes through its MCP server. It can do all of that in a single run. The supervised approach splits the work into small steps and asks the agent to stop after each one, so I can review the result before it moves on.

The most important rule here is to never delegate critical thinking to the agent. You can delegate the typing, but you should still question the plan, the design, and the tests yourself. An agent can sound confident and still be wrong, and you are the one responsible for the app you ship.

Let's start with planning. I never ask an agent to implement a feature right away. Fortunately, Xcode has a plan mode, where the agent proposes changes without touching the code. All you need to do is start your prompt with the */plan* command.

> /plan Build a sleep summary card for the today screen. It should show last night's sleep duration, the progress toward the sleep goal, and the bedtime. List the files you will touch and the types you will introduce.

Xcode shows the plan in the artifacts pane, next to the conversation. You can annotate any part of the plan and send your comments back to the agent, and repeat that until you are happy with the result. Xcode asks for your approval before implementing the plan.

The plan is the cheapest place to catch a mistake. Usually, I correct a few things here, like reusing an existing model instead of introducing a new one or keeping the formatting logic outside of the view. The agent starts writing code only after I approve the plan.

```swift
struct SleepSummary: Hashable, Sendable {
    let duration: Duration
    let goal: Duration
    let bedtime: Date

    var progress: Double {
        min(duration / goal, 1)
    }
}

extension SleepSummary {
    static let preview = SleepSummary(
        duration: .seconds(7 * 3600),
        goal: .seconds(8 * 3600),
        bedtime: .now
    )

    static let goalReached = SleepSummary(
        duration: .seconds(9 * 3600),
        goal: .seconds(8 * 3600),
        bedtime: .now
    )
}
```

As you can see in the example above, the agent introduces the *SleepSummary* type that we agreed on in the plan, along with a couple of static instances for previews. It is small and easy to review, and that's the point. Ten small diffs are much easier to understand than a single huge one.

The next step is prototyping, and it is my favorite one. Instead of asking for a single view, I ask the agent to build three or four prototypes of the same card. Agents are fast at generating UI, and it costs me nothing to look at a few options before committing to one.

> Build three different prototypes of the sleep summary card using the SleepSummary type. Put every prototype in a separate view with its own named preview. Don't wire anything into the today screen yet.

```swift
struct SleepSummaryRingView: View {
    let summary: SleepSummary
    var body: some View {
        // ...
    }
}

struct SleepSummaryBarView: View {
    let summary: SleepSummary
    var body: some View {
        // ...
    }
}

struct SleepSummaryCompactView: View {
    let summary: SleepSummary
    var body: some View {
        // ...
    }
}

#Preview("Ring") { SleepSummaryRingView(summary: .preview) }
#Preview("Bar") { SleepSummaryBarView(summary: .preview) }
#Preview("Compact") { SleepSummaryCompactView(summary: .preview) }
```

Here we have three prototypes, each with its own named preview. The agent can render every preview and look at the result, but I still open the canvas and switch between them myself. Picking a design is not something I want to delegate. I know how the rest of the today screen looks, and I know which option fits it. Once I choose, I ask the agent to remove the other prototypes.

![sleep-summary-prototypes](/public/sleep-summary-prototypes.png)

Now, let's talk about previews as a review tool. A single preview with perfect data hides a lot of issues. That's why I ask the agent to cover edge cases of the chosen view with additional previews.

```swift
#Preview("Goal reached") {
    SleepSummaryRingView(summary: .goalReached)
}

#Preview("Accessibility size") {
    SleepSummaryRingView(summary: .preview)
        .dynamicTypeSize(.accessibility3)
}

#Preview("Dark mode") {
    SleepSummaryRingView(summary: .preview)
        .preferredColorScheme(.dark)
}
```

As you can see in the example above, we have previews for the goal reached state, large accessibility text, and dark mode. Keep in mind that agents are very optimistic about their own work. An agent can render a preview with truncated text and happily report that everything looks great. I've seen it more times than I'd like to admit. So, I go through every preview with my own eyes.

> To learn more about previews, take a look at my ["Mastering Preview macro in Swift"](/2023/10/17/mastering-preview-macro-in-swift/) post.

Testing comes next. I ask the agent to write tests for the logic, not for the view, and I read the tests before they run. I want to be sure that they check behavior instead of repeating the implementation.

```swift
import Testing

struct SleepSummaryTests {
    @Test(arguments: [8, 10, 12])
    func progressIsCappedAtOne(hours: Int) {
        let summary = SleepSummary(
            duration: .seconds(hours * 3600),
            goal: .seconds(8 * 3600),
            bedtime: .now
        )

        #expect(summary.progress == 1)
    }
}
```

Here we use a parameterized test to verify that progress stays at one once we reach the goal. The agent runs the tests in Xcode and reports the results. There is one rule I always state explicitly: the agent should never change a test to make it pass without asking me first. A green test suite means nothing if the agent rewrote the expectations.

> To learn more about parameterized tests, take a look at my ["Introducing Swift Testing. Parameterized Tests."](/2024/11/12/introducing-swift-testing-parameterized-tests/) post.

The last step is localization. The agent adds user-facing strings to the String Catalog with comments for translators, fills in the translations, and uses the generated symbols in code.

```swift
struct SleepSummaryRingView: View {
    let summary: SleepSummary

    var body: some View {
        VStack {
            Gauge(value: summary.progress) {
                Text(.sleepSummaryTitle)
            }
            .gaugeStyle(.accessoryCircularCapacity)

            Text(summary.duration, format: .units(allowed: [.hours, .minutes]))

            LabeledContent {
                Text(summary.bedtime, format: .dateTime.hour().minute())
            } label: {
                Text(.sleepSummaryBedtime)
            }
        }
    }
}

#Preview("German") {
    SleepSummaryRingView(summary: .preview)
        .environment(\.locale, Locale(identifier: "de"))
}
```

As you can see in the example above, we use the symbols that Xcode generates from the keys in the String Catalog. There are no string keys to mistype, because the compiler checks them for us. The format styles handle duration and time for every language. I review the String Catalog diff, including the comments, and use a localized preview to make sure that longer translations still fit the card.

> To learn more about localization, take a look at my ["The many faces of localizable strings in Swift"](/2026/11/07/the-many-faces-of-localizable-strings-in-swift/) post.

Supervising every step might look slower than letting the agent run on its own, but in my experience, it is the opposite. I catch mistakes while they are still cheap, I make every design decision myself, and I end up with code I understand and can maintain. I hope you enjoy the post. Feel free to follow me on [Twitter](https://twitter.com/mecid) and ask your questions related to this post. Thanks for reading, and see you next week!
