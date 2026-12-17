# GitHub Codespaces ♥️ Ruby on Rails

Welcome to your shiny new Codespace running Rails! We've got everything fired up and running for you to explore Rails.

You've got a blank canvas to work on from a git perspective as well. There's a single initial commit with what you're seeing right now - where you go from here is up to you!

Everything you do here is contained within this one codespace. There is no repository on GitHub yet. If and when you’re ready you can click "Publish Branch" and we’ll create your repository and push up your project. If you were just exploring then and have no further need for this code then you can simply delete your codespace and it's gone forever.

## Lint Rails templates

GitHub Actions runs [Herb](https://herb-tools.dev/) on HTML ERB views and fails on warnings or errors. To run the same check locally with Node.js 24:

```sh
npm exec --yes --package=@herb-tools/linter@0.11.3 -- herb-lint app/views --fail-level warning
```
