# Progressive Enhancement, what about it?
Developers always want to create the coolest website with the most modern features. This is not always good for your website. A lot of these features are not supported in older browsers and older devices. The internet is for everyone. That is why there needs to be a good balance between a usable website for everyone and an awesome one.

## Where lays the focus?
The most important part of a website is its content. Without content, there is nothing. So start with the HTML. Make a semantic structure and try not to use very new elements. If you are not sure if it is well supported, you can use [Can I Use ... ?](https://caniuse.com/). This is a great website that shows which browsers support what and which don't.

If you are done with your HTML you can go to the CSS. You can make your website look nice, but start with some basic styling. Basic styling can be `font-size`, `padding`, `margin`, `background`, etc. 

Only if really necessary you can use Javascript. Use it for stuff like buttons or other small, but important, interactions.

## Progressive Enhancing
Now that you have the base of your website you can focus on making a website cooler. If you want to add some cool features, interactions, animations or any other nonsense to your website, make sure to use Feature Detection.

Feature Detection is a way in coding to detect if a specific feature is supported by the browser before actually getting activated. In javascript it works like so:
```
if ("geolocation" in navigator) {
  navigator.geolocation.getCurrentPosition(function(position) {
    // show the location on a map, perhaps using the Google Maps API
  });
} else {
  // Give the user a choice of static maps instead perhaps
}
```
Feature Detection is also possible in CSS:
```
@supports (display: flex) {

  body {
    display: flex;
    justify-content: space-around;
    align-items: center;
  }

}
```

Using feature detection you can decide how your website looks and acts on every browser.

## Source
- https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement
- https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Feature_detection