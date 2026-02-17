# Creating a web site with codex (one page)


Install codex:
```
brew install codex
```
Authorize codex (when you run it the first time):

```
codex
```
Went back to my chatGPT instance and logged in via the browser.

```
>
```
is the codex prompt.

```
> Create me a simple svelte-based web app. This site will be a personal
    portfolio, minimalist design, with sections for "About Me", "Projects",
    "Artwork" and "Contact".
```
In a separate command line window, within the codex-website directory, I ran (you can use npm too):

```
pnpm i

pnpm dev --open

```

This will display changes in the web browser as they occur.

Let's add a name.

```
>  put my name, "Al Einstein" instead of "Your Name"
```

Let's change the background color.

```
> make background a purple to red diagonal gradient
```

Change background of Projects.

```
> change the background color of projects to blue.
```

Need to make the text white.

```
> change the text color to white
```

Add a row of images.

```
> generate some artsy images and put them in the Artwork section
```

Add a picture.

```
> Add picture below the Contact line from the file ../1.jpeg
  and center it
```

Simple but huge as far as understanding the capability. Future is looking pretty good!

Here is the [web page](https://codex-website-chi.vercel.app/)