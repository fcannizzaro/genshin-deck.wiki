# HoYoLab Authentication 

## Browser

1. Open [HoYoLab](https://www.hoyolab.com/) and login
2. Press <kbd>F12</kbd>
3. go to Application > Cookies and copy `ltoken` and `ltuid` 

> ![image](https://user-images.githubusercontent.com/6225939/176771144-882a2cd1-6916-4323-b6ff-cd0f3405531b.png)

or paste this line on `console` and press <kbd>Enter</kbd>

>```js
>document.cookie.split("; ").forEach(b=>{let[a,...c]=b.split("=");["ltuid","ltoken"].includes(a)&&console.log(a,c[0])})
>```
> that will print
> ```
> ltoken YOUR-LTOKEN-HERE
> ltuid YOUR-LTUID-HERE
> ```

## Stream Deck
Compile with your `UUID` and the previous extracted fields

![image](https://user-images.githubusercontent.com/6225939/176771259-360c3391-ce46-4413-831a-e56857666df1.png)