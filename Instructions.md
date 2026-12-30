You’ll be working from the comfort of your own IDE. Open the terminal, navigate to where you store your projects, and run two commands:

^^^^ THANK GOD ^^^^


git clone git@github.com:tripleten-com/ai-se_image-gallery.git
cd ai-se_image-gallery

Then, open the folder in VS Code to get started!
Link the repo to your GitHub account

You’ll be working on this project throughout the sprint, so we recommend linking it to your GitHub account. Create a GitHub repository called ai-se_image-gallery and copy its URL.

Next, run these commands, replacing REMOTE_REPO_URL with the URL of the repo you just created:

git remote set-url origin REMOTE_REPO_URL
git push -u origin main

The solutions

This is the first in a series of related lessons. We’ve compiled the solutions to each practice task in a separate repository: https://github.com/tripleten-com/ai-se_image-gallery_solutions

You’re free to refer to it or clone it to your computer for a closer inspection, but we strongly recommend you attempt the task before doing so.
The Figma

Here is the Figma you’ll use for reference:Image Gallery Responsive Design Version 1. The sizes of some elements may have changed slightly since you last used this app.

In the Figma document, you’ll find two pages:

The cover, which is displayed in the document's thumbnails. You can ignore this page.
A page with two design frames: desktop and mobile.
Where to place media queries?

You’ve been given two Figma frames: one at 1440px and one at 393px. Is that where the media queries should be set? No, it’s not that easy. This Figma just shows what the page should look like at specific sizes. We need to decide where to place the media queries to implement this design and ensure the page looks good at all other dimensions.

In this lesson, we’ll set the media query at 600px. We’ll explain why we chose this number later, when we implement the image grid and carousel.
What do we need to change?

Focus on the top of the page. This includes:

The padding around the page class. The top and bottom remain the same, but the left and right need to change.
All elements and distances from the top down to the section title.
The distance between the section title and the cards.
There are no major layout changes for these elements: just adjustments to dimensions and font sizes. Most changes will automatically apply to both views. The section titles are the only exception.

⚠️ You shouldn’t be writing every number you find in Figma in the media query.

For example, on mobile, the distance between the Image Gallery title and the nav links is much smaller. But this distance is controlled by Flexbox, and will vary naturally. Trying to add the smaller size as a margin (for example) would cause problems.

⭐ When making changes, make sure you are changing the correct property. For example, the distance between the section title and the images should be reduced from 40px to 20px. To do this, you need to change the bottom margin of the section title. If you had instead changed its bottom padding or the gallery's top margin, you’d have increased the dimension, not decreased it.

🔧 Use the developer tools to see how the page looks on smaller screens. Use the gallery for this, because the carousel view will be distorted. This will help you know what needs to be changed, and what will happen automatically (like the decreasing distance between the header elements).
⌨️ Practice 1

At the bottom of the CSS file, add a media query that affects all screens 600px wide or smaller.  Add all necessary styles inside this media query. ⇒ See Hint 1 in the toggle below

Start at the top and work your way down.
Check the dimensions of each element. This includes (but isn’t always limited to): 1. Height and width. 2. Margins, padding, and gaps. 3. Font-size.
If the dimension differs from the desktop view, add a rule to the media query that adjusts it.
If a style is unchanged, don’t add it to the media query.
