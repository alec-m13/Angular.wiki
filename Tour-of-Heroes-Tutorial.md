Angular has a tutorial [here](https://angular.io/tutorial) where they walk you through building an app. The app is some kind of management favoritism program, we'll see when it's done. It might just be a way of viewing a registry.

This tutorial is pretty clear so I don't feel the need to expand on it. If anything comes up I'll mention it.

I made one change and saw it in my local version of the app. I want to see if I can push the change before I go any further. First I push my Angular repo to GitHub. I'm not even sure that's necessary but I'll continue to do it anyway. Here are the build steps:

- Push to Angular repo
- Build app with `ng build --base-href "https://alec-m13.github.io/Angular/"`
- Publish app with `npx angular-cli-ghpages --dir=dist/Angular`

I did this to my changed version and after a little time it worked. The live version [here](https://alec-m13.github.io/Angular) reflected the changes. Whew.