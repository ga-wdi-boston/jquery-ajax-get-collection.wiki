Welcome to the jquery-ajax-get-collection wiki!

Each of the following will have a master and a solution branch. The master branch should be based on the previous lessons' solution branch so that the code flows correctly.

1. Jquery Ajax Get Collection

2. Jquery Ajax Get Element

3. Jquery Ajax Delete

4. Jquery Ajax Patch

5. Jquery Ajax Post

## Instructions for preparing the master branch from previous solution branch
- Do this just like you would prepare a repo from template
- Add the previous lesson as a remote: `git remote add previous <previous talk's url>`
- Fetch the remote `git fetch previous`
- `git diff previous/solution --name-status`
- `git checkout previous/solution <code file or directory name name>`
- etc etc...

## Steps for each talk should go something like this:

### Prepare training repo

### Set up server
 - run server

### Demo 1

use browser to HTTP verb the resource

### Demo 2
use Curl to HTTP verb the resource

### Code Along: `curl`
write curl command to script

### Code Along: Ajax to do same thing

- Add form to `index.html`.
- Add a submit input to the form.
- Add a submit handler to the form in the document ready event in `assets/scripts/index.js`.
- Add a success and fail handler to `assets/scripts/books/ui.js`.
- Add a method in `assets/scripts/books/api.js` that:
  - uses the HTTP verb (i.e. `GET`)
  - uses appropriate resource url (i.e. `/books`)
  - returns the Ajax call object (promise?)

- Within scripts/index.js, and within the `document.onReady()` call (shorthand: `$(() => {}`), invoke the HTTP verb event method (i.e. `onGetBooks`) from the submit handler, passing the success and fail callbacks.
- possibly adjust index.html form to have an id / class to target it appropriately within the submit handler within `index.js` 
