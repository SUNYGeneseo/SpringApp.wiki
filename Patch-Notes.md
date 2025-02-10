These are the patch notes for the application. This page is meant to provide a more human readable explanation of changes rather than needing to search through the app's commit history, especially since some changes were made prior to the app using version control. To make things easier for readers, use headers and put the most recent changes at the top.

# 02-07-25 - 1.1.2
* Added GitHub repo link to nav bar and About page.
* Added `lang` attribute to `html` tag on HTML pages for accessibility.
* Fixed the collapsible nav menu for the About and Example pages when in mobile view.

# 02-06-25 - 1.1.1
* Changed JavaScript and CSS links in HTML pages to point at unminified versions for the move to GitHub Pages.

# 12-04-19 - 1.1.0
* Rebuilt the examples page to include information on damping and a new design with collapsible equations.
* The solutions steps have also been updated to include information on damping.
* Added some validation to inputs.
* Added display text to the top of the spring canvas to point out its damping.

# 09-30-19 - 1.0.4
* Fixed bad indexing in a solution step that broke execution for solving homogenous equations.
* Added error handling to solution step calculation to prevent this error from happening again.

# 09-16-19 - 1.0.3
* Added logic for the main app that prevents masses and spring constants that are less than or equal to 0.

# 09-09-19 - 1.0.2
* Fixed a problem with the solution steps not clearing properly for Runge-Kutta.
* Added additional solution steps for inhomogeneous equations.
* Added creator names to the index page and updated the CSS file with classes for this.

# 05-17-19 - 1.0.1
* Fixed a small problem with the spring animating in the wrong direction.

# 05-16-19 - 1.0.0
* Initial release!