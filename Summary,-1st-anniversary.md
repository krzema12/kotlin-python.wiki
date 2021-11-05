It's been a year since project's inception, so I thought I'll give you a short update how it goes.

# Two contributors, JetBrains' support

First and foremost, I'm happy to share that [Sergei "SerVB" Bulgakov](https://github.com/SerVB) joined the project! He works for JetBrains, on [Projector](https://lp.jetbrains.com/projector/) project, and he decided to devote 20% of his time for Kotlin/Python. Let me put it straight: if not Sergei, the project would be either dead or at most 20% of what it's now. Every Friday he pushes stuff forward, step by step. Thanks to the fact that Sergei works for JetBrains, it's also easier for him to get in touch with the Kotlin team. In fact, the Kotlin team has been helping us in a form of advising what patch to take during implementation, hinting how stuff works in other backends, and so on. You can be a witness of this great cooperation on [#python-contributors](https://kotlinlang.slack.com/archives/C0289CS37AS/) Slack channel.

# Progress

Does it work good enough to be usable? Well, we're not there yet. However the progress we're making is systematic and looks promising. As our main metric how far we are, we assume the number of passing platform-agnostic box tests. Box tests are simply end-to-end tests of the compiler, taking a sample Kotlin code that does something and is expected to return `"OK"`. Here's a visualization made from the project's git history:

![Box tests history](https://raw.githubusercontent.com/krzema12/kotlin-python/python-backend/python/experiments/git-history-plot.svg)

It's updated dynamically so reading this post a year after publishing will show even greater progress.

# Talk is cheap, show me the code

Basic language features are implemented, but the standard library is almost unusable yet. Here are examples of what's already possible:

...

To give you a clue what's not working yet and why:

...

See our custom end-to-end tests to learn more: [link]

# Development workflow

- show DEVELOPMENT.md

# What's next

Well, we are going to push it further bit by bit, hoping that we'll keep the pace. Any help is greatly appreciated - the dev workflow described above makes it pretty simple to contribute. The goal for now is providing unidirectional Kotlin to Python compilation, so you won't be able to consume the generated module from Python yet. You will, however, be able to write simple console apps in platform-agnostic Kotlin, running with the Python runtime.

In case of any questions, feel free to reach us at #python or #python-contributors, depending on your will to use or contribute to the project.