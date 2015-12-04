## Asynchronous Navigational Header
![](http://j4p.us/image/3Z411U0Q3s2S/ant.png)

Asynchronously browse and create resources using a progressively enhanced table. Inspired by the acknowledgement that entire Github repositories are navigated this way, this component allows &#8220;folders&#8221; of content to be traversed with ease. The current directory, or `cd`, is displayed above the table. Each folder within the current directory component is clickable and opens that directory below. It would be great if users could type within the `cd` bar using tab completion just like in the terminal to set the path as well, but this feature has not been actualized.

As seen on [Markup.tips](http://markup.tips).

![](http://j4p.us/image/3s1G0Y0y3n2B/Screen%20Shot%202015-12-04%20at%205.30.10%20AM.png)

Being Progressively Enhanced and developed HTML&ndash;first, this component can be enhanced to be framework agnostic. The component currently makes use of a React driver but VanillaJS and AngularJS drivers are up for consideration on the roadmap.

I love a lot of things about the ANT component. Especially when considering that like anything else on an HTML page it can be [stuck above the fold](http://markup.tips/tips/sticking-components-above-the-fold.html#focus) so that it is initially scrolled passed but easily accessible. I like to think of this one&ndash;column layout that doesn't rely on any sort of off&ndash;canvas navigation as &#8220;vegan&#8221; because it doesn't not have any sort of &#8220;hambuger menu&#8221;. While I think this vegan approach makes a lot of sense, I'm sure there are many users out there who would disagree and take their user experience with a double patty and cheese. To keep our menu satisfactory to a variety of users, I think an off&ndash;canvas navigation layout should be available perhaps as a configurable System Setting.

## Off-Canvas Navigation

This is an alternative pattern to the [ANT Component](#asynchronous-navigational-header). A more Foundation style approach with an off&ndash;canvas menu slides out and allows multiple levels of navigation, such as Resources or sections of the admin to be navigated. This has the advantage and disadvantage of being &#8220;out of the way&#8221; to users.

No PoCs of this component have been actualized as part of H.1. but a theme flavored with Foundation could easily make use of the [Foundation Off&ndash;canvas](http://foundation.zurb.com/sites/docs/v/5.5.3/components/offcanvas.html) component.

![](http://j4p.us/image/3K210g3A3P2c/off-canvas.png)