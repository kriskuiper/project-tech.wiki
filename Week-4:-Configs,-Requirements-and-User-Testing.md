# Installing extensions and define app requirements

## Installing a code linter
### ESLint
ESLint is a JavaScript linter that searches the code for predefined errors. You can define your code standards in the `.eslintrc` file. You can, for example, define that you must always use double quotes when writing a string.

#### Why ESLint?
ESLint makes my code more bug-free before it runs. It catches syntax and predefined styling rules before the code runs in a live environment. You can define the styling rules in a `.eslintrc`. Some rule that I defined in the `.eslintrc` is that with every string I have to use two quotes around it:
```js
// This is okay
function helloWorld() {
  return "Hello world"
}

// Here ESLint will put out an error
function helloWorld() {
  return 'Hello world'
}
```

## Installing extensions
### New Theme: Monolite
*Monolite* is a dark theme that, to me, has an awesome color scheme:

![Monolite theme in my editor](https://github.com/kriskuiper/project-tech/blob/master/assets/monolite-theme.png)

#### Why Monolite?
Besides the nice colors it also lets me know which parameters or variables I (haven't) used in my code. So it's easier for me to see which variables or parameters I have to use (or delete of course).

### ESLint
The ESLint extension works together well with the ESLint linter.

#### Why ESLint?
By installing the extension I don't have to run `npm lint` which I've set up to lint my code in the terminal, the extensions lints my code live in the editor, so errors get thrown at me when I make a styling mistake.

### GitLens
GitLens lets me see which piece of code was written with which commit, live in my editor:

![GitLens in my editor](https://github.com/kriskuiper/project-tech/blob/master/assets/gitlens.png)

#### Why GitLens?
To me, GitLens is very useful because you can easily see when you've committed some code snippet. I think it will become even more useful when working in a team because you then can see who committed what live in your editor.

## Usability test results
I've had three usability tests when the project was half-done. I gave every user the same couple of tasks. After the test they had the ability to give me feedback on the usability and design of the app. Here are the summarized results:

### Test 1:

#### Tasks:
* Create an account on Cyclove
* Go to some other users' post

#### Results:
The user had some trouble finding the right button for creating an account. The user found the form for creating an account a bit overwhelming because there were no sections. The user found it very easy to find and read an other users' post.

#### Caveats:
`none`

### Test 2:
#### Tasks:
* Log in to your Cyclove account
* Add a post to your feed

#### Results:
The user found it relatively easy to log in. However, she found it obsolete to have to fill in her first- and last name again while logging in. The user had some trouble finding how to add a post to their feed. After she found out how she didn't clearly understand what the 'bike' stood for in the 'Add post' form.

#### Caveats:
`The buttons were redesigned to not be transparent but blue for this test.`

### Test 3:

#### Tasks:
* Create an account on CycLove
* Add a post to your feed and then read the first next feedpost

#### Results:
The user easily found the right button to create an account. The form, on the other hand, was a bit overwhelming. The user found the form of adding a post a bit overwhelming, nevertheless he created the post with some ease and understood the 'bike' label. After creating his own post it was quite easy to read the first next post.

#### Caveats:
`CSS was turned off for this test.`

### Takeaways from the user tests
1. Split the form of creating an account up in multiple sections
2. Split the form of adding a post up in multiple sections
3. Rewrite some labels of the inputs to be clearer
4. Website works well without JS and CSS

## Requirements list
### The Job Story:
> When I am searching for a date to cycle with, I want to know what others are doing and where they are cycling, so I can find a date that I can cycle with.

### Requirements (MoSCoW)
* Must have
  1. A possibility for the user to update their status
  2. The users must be able to post where they cycled
  3. The users must be able to post how they experienced their cycling route
* Should have
  1. The users should have a quick overview of who's cycling near them
  2. The users must be able to add some images to their posts so they can let others see how awesome it was
* Could have
  1. The app should know the location of the user so they don't have to fill in their location all the time when adding a new post to the timeline
* Would have
  1. It would be nice if the users had an overview of where everyone is cycling in a map of some sorts
  2. It would be nice if the users can log in via Strava so they can use their cycling data from there

