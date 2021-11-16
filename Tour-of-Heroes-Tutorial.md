Angular has a tutorial [here](https://angular.io/tutorial) where they walk you through building an app. The app is a staff register. I will choose an alternate view on this; calling my fake staff "heroes" feels like I'm compensating for exploiting them. Moreover changing the name like this gives me more interaction with the code instead of copying and pasting it all.

This tutorial is pretty clear so I don't feel the need to expand on it. If anything comes up I'll mention it.

I made one change and saw it in my local version of the app. I want to see if I can push the change before I go any further. First I push my Angular repo to GitHub. I'm not even sure that's necessary but I'll continue to do it anyway. Here are the build steps:

- Push to Angular repo
- Build app with `ng build --base-href "https://alec-m13.github.io/Angular/"`
- Publish app with `npx angular-cli-ghpages --dir=dist/Angular`

I did this to my changed version and after a little time it worked. The live version [here](https://alec-m13.github.io/Angular) reflected the changes. Whew.

One hurdle right off the bat: I chose sass instead of css. I will have to remember that whenever I add stylesheets. The first step after changing the title (which is the change above) is in the project-wide css, which for me is project-wide sass. I have to learn sass for this. No problem, it's probably not hard. Without learning any of what sass is, I just removed all semicolons and curly braces and fixed the tabs. Compiled, all is good.

At one point I was annoyed with how the ids were displaying. It's the classic spacing problem with digits, should `2` have the same width as `20`? I decided to fix it by padding with leading 0s. This was a great exercise in understanding the structure of the code. I decided to add an optional property `idString` to the `Staff` interface (so that I could continue declaring staff as `{id: #, name: "..."}`) and then format the right length upon populating the Staff component with the array of staff. This worked and seems well structured. The other option was to format the id string upon accessing each member's id, but that would be a lot of unnecessary computation. An even better option than what I have would be to use the full power of Sass and instead set a width based on the maximum id, updating that max as necessary, but I don't want to figure that out at the moment. Come to think of it, the best option would be to use a table instead. I do love a good old fashioned HTML table.