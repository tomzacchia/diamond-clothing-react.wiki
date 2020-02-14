# Why

Long ago when I first started learning web development I remember being amazed at how one could leverage CSS to style HTML elements. I remember writing huge blocks of CSS that were not reusable but slowly learned about component based approach to writing CSS classes and eventually stumbled upon the SASS, a CSS preprocessor. I have been using SASS for close to 3 years now and could not really imagine any other way of styling components. In one sense what I really enjoy about SASS are features such as variables, mixings and nesting (CSS does allows for the declaration of variables but the notation in SASS is much cleaner in my opinion).

When [Andrei](https://github.com/aneagoie) first presented the concept of Styled Components I was extremely reluctant to accept this new approach. [Twitching face](https://giphy.com/gifs/iTOSoEs4eFwqs). However my attitude towards Styled Components slow changed as I wrote more of them. In particular I remember the exact moment when I saw their usefulness.

# Before
____

I wanted to create a reusable custom button component that could accept a number of props and be styled according to the props it receives. Prior to the implementation of styled components the solution that I used was to store a default CSS class name inside a variable. Inside the return statement of the Custom Button functional component there were 2 if statements that changed the CSS class name.

```javascript
  let buttonClassName = 'custom-button';

  if (isGoogleSignIn) buttonClassName += ' google-sign-in';

  if (inverted) buttonClassName += ' inverted';
```


Component: [Custom Button](https://github.com/tomzacchia/ecommerce-project/blob/master/src/components/custom-button/custom-button.component.jsx)
Component style: [Custom Button Styles](https://github.com/tomzacchia/ecommerce-project/blob/master/src/components/custom-button/custom-button.styles.jsx)
