This is a reproduction of an error occurring when React Compiler is enabled for a React Native app with Storybook.
Trying to run storybook results in 
```
 ERROR  [TypeError: ri is not a function (it is undefined)]
```
Which appears to be a problem caused by incorrect bundling. 

This app was created by running `npx create-expo-app --template expo-template-storybook <name>`, and then installing `babel-plugin-react-compiler` and enabling React Compiler in `app.config.js`.

I ran
`npm run storybook:ios` which resulted in this error:
```
 ERROR  [TypeError: ri is not a function (it is undefined)]
```
