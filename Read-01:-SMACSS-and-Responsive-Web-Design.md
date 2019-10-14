More and more users are turning to mobile internet usage, making responsive web design vital to the success of modern online businesses and web sites. Responsive web design is the process of making a web page display differently based on the size of the view port being used. This can be done by using relative sizing such as percentages or ems during the web page's design, or also some relative length units introduced by CSS3. Such as, viewports width, viewports height, viewports min and viewports max.

 

The formula for identifying what the percentage proportion of a flexible layout should be is:

target / context = result

In other words, if you have an element which has a 'target' margin and size and you know that the size of the parent element is 538px, the formula might looks something like this:

For calculating target margin -

15px (margin aka target) / 538px (parent element aka context) = .02788104 or 2.788104%

For calculating element size -

300px (size aka target) ÷ 538px (parent element aka context) = .55658627 or 55.658627%

Then when designing your page in CSS, instead of using a fixed measurement unit (the above formula can be used for any fixed measurement unit, not just pixels) you would replace it with the elements percentage value instead.

Ex.

.element {

margin: 2.788104%

width: 55.658627%

}

 

In addition to relative sizing, a designer should also use media queries to specify different styles for different browsers or devices. Using media queries you can design a webpage first for a mobile device and then layer on design elements as the viewport gets larger, i.e. from mobile to tablet to laptop to desktop. By designing this way you are able to make your webpage act more efficiently thus saving your viewer's bandwidth. Following media queries is flexible media, which is the process of video, photos and other media scalable to the size of the device. All three of these, flexible layout, media queries, and flexible media, must be used in conjuncture for a truly responsive web design experience.