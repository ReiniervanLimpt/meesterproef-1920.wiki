## CSS to the rescue by rubric

## You can show that CSS can be used for more than styling

I used CSS primarily to stimulate the user experience, with subtle animations and feedback with transitions and responsive breakpoints the webpage feels fluent and intuitive.

![smooth](https://user-images.githubusercontent.com/36195440/86143059-3c057a80-baf4-11ea-996c-0332e47ab596.gif)

## You can show that you can use the cascade and inheritance

Ive learnt to write sas, this was very helpfull to specifically adress child elements within loads of parent elements, for example:

```javascript
#complete-goals__container {
  & .goal-completer {
    font-size: 1em !important;
    height: auto;
    margin-top: 10px;
    margin-right: auto;
    margin-left: auto;
  }

  overflow: hidden;
  width: 100%;
  background-color: #dfefed;
  & form{
    align-items: center;
    text-align: center;
    width: 100%;
    flex-wrap: wrap;
    & label{
      width: 20%;
    }
    & input[type="range"]{
      width: 40%;
      & :focus{
        outline: none;
      }
    }
    & .datePicker{
      align-items: center;
      width: 40%;
    }
    & textarea {
      border-radius: 5px;
      font-family: publicSans, sans-serif;
      padding: 2em;
      border: none;
      margin-top: 2em;
      display: block;
      width: 100%;
      height: 100px;
    }
    & input[type="submit"]{
    height: auto;
    margin-left: auto;
    margin-right: auto;
    }
  }
}
```

We also had some class and id naming conventions using [BEM](http://getbem.com/naming/) class naming, this was realy necessary for us to avoid having merge conflicts when styling elements.

## Is interactivity enhanced within in given CSS scope?

I utilized CSS primarily to show and hide content only when it was or wasnt needed, adding in animations and injecting classes into elements at the right time to give proper feedback to the user.

### for example here is a small section of code used for toggling the goals forms from the gif above

```javascript
function toggleGoalForm() {
    if (goalFormContainer.classList.contains('hidden')) {
        goalFormContainer.classList.remove('hidden');
        goalFormContainer.classList.add('visible');
        goalFormContainer.classList.remove('shrink');
        goalFormContainer.classList.add('expand');
    } else {
        goalFormContainer.classList.add('hidden');
        goalFormContainer.classList.remove('expand');
        goalFormContainer.classList.add('shrink');
        setTimeout(function() {
            goalFormContainer.classList.remove('visible');
        }, 300);
    }
}
```

## Creating responsive layouts
I created most of the breakpoints and was responsible for making the style consistent across all pages.

![doelen responsive](https://user-images.githubusercontent.com/36195440/86150187-58f27b80-bafd-11ea-865b-904697102968.gif)
