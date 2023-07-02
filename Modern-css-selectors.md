
 # Modern Css Techniques

## Introduction 

In this article i will walk you through some of the amazing css technics i learnt during this minor. I am so glad to come across these css technics. It makes designing a website way easier and fun. 




 ## Has()Selector 
   CSS selectors provide a powerful way to target and style specific elements on a web page. One particularly useful and relatively new selector is :has(). Introduced in CSS Selectors Level 4, the :has() selector allows you to target elements based on whether they contain specific descendants. Let's delve into this selector and explore some practical examples of how it can be utilized.


### How does it work? 
The :has() selector targets elements that contain one or more descendants that match the specified selector. It enables CSS to traverse the DOM (Document Object Model) and apply styles based on the existence of certain elements within a parent.


### Example 1: Styling Nes

https://github.com/Whtneyas/weekly-nerd-2223/assets/90154152/3a035535-9203-4946-a47a-88101de84001


## ::Before and ::after selector 

The `::before and ::after` selectors are pseudo-elements in CSS that allow developers to insert content before or after an element's content. These pseudo-elements can be used with any HTML element and are defined using the ::before and ::after selectors, respectively. By utilizing these selectors, you can enhance the presentation, add decorative elements, and even create interactive features.

The primary purpose of the `::before and ::after `selectors is to add content to an element. This content can be text, images, icons, or even generated elements. By using CSS properties like content, display, and position, you can inject content into elements without modifying the HTML structure. This technique is particularly useful for creating decorative elements or incorporating additional information without cluttering the markup.

### how it works? 

In this example, we have an anchor <a> element with the class icon-link. We want to add an icon before the link text. To achieve this, we use the ::before selector to target the pseudo-element before the link.

     <a href="#" class="icon-link">Click me</a> 



In the CSS code, we specify the content property as "\f0e0". This value represents the Unicode character for the desired icon. In this case, we assume that we're using the Font Awesome 5 Free icon font, which includes the icon represented by the Unicode value \f0e0.

Next, we set the font-family property to "Font Awesome 5 Free" to ensure the correct font is used to render the icon. Make sure the icon font is properly loaded and accessible in your project.

Finally, we add a margin-right of 5px to create a small gap between the icon and the link text

     .icon-link::before {
                content: "\f0e0";
                font-family: "Font Awesome 5 Free";
                margin-right: 5px;
             }

You can find the demo in my codepen [here](https://codepen.io/Whitneyas/pen/QWJgjwE)

 ## Container queries 
Container queries is a game changing feature that has changes the flexibility and control to  respnsiive web design . Container queries allow CSS styles to respond to the size of an element's container rather than the viewport. This means that the styles of an element can change dynamically based on its own dimensions, making it easier to create components that adapt to various container sizes.

### How to use it? 
In this example, we have a container <div> with the class container. It has a custom attribute data-container-width set to "large". Inside the container, there is a <h1> element with the class title and a <p> element with the class description.

           <div class="container" data-container-width="large">
               <h1 class="title">Responsive Heading</h1>
               <p class="description">Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
           </div>

The CSS code styles the container, title, and description. The container has a fixed width, padding, and a background color to give it some visual representation. The title has a font size of 24 pixels and a margin-bottom of 10 pixels. The description has a font size of 16 pixels.

The interesting part is the container query applied in the CSS code. The selector .container[data-container-width="large"] .title targets the title element within the container with data-container-width set to "large". In this case, the font size of the title is increased to 32 pixels.

            .container {
                  width: 300px;
                  padding: 20px;
                    background-color: #f0f0f0;
                 }

             .title {
                  font-size: 24px;
                  margin-bottom: 10px;
             }

            .description {
                   font-size: 16px;
                    }

            .container[data-container-width="large"] .title {
                                                  font-size: 32px;
               }
When you view the page, the title inside the container will have a larger font size due to the container query. By changing the value of data-container-width to a different category (e.g., "small"), you can observe the font size adjustment based on the container size.

You can find the demo [here](https://codepen.io/Whitneyas/pen/OJagyMP)

## Transform 
CSS Transform is a module that provides methods for transforming the position, size, and orientation of elements in 2D and 3D space. It includes various transformation functions that can be applied to elements, such as translate, rotate, scale, skew, and matrix transformations. These functions allow you to modify an element's appearance without affecting its layout or other elements around it. I mostly follow people on instagram who give a short explanation of css techniques with this using visuals. This is a very good example to make understanding css transform easy. 

https://github.com/Whtneyas/weekly-nerd-2223/assets/90154152/77a13a43-998c-44d8-870e-3cbaa2c02630



## Resources 
codewithshobhit on instagram



                   
            




