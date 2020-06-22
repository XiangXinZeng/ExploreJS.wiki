### Stack usually has the following functions:
- push(value)
- pop()
- peek(), and 
- size / length property

> 1. An array is a stack

```JavaScript
function isPalindrome(word){

    let letters =[];
    let rword = "";

    for(let i = 0; i < word.length; i++){
        letters.push(word[i]);
    }

    for(let i = 0; i < word.length; i++){
        rword +=  letters.pop();
    }

    return word === rword;
}

console.log(isPalindrome("racecar")); //true
console.log(isPalindrome("windows")); //false
```
> 2. Prototypical stack
