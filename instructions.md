Here's a simple coding exercise on using conditionals and functions for user login:

**Objective:** Create a simple program that prompts the user for their username and password, then checks if they match the correct credentials using a function and conditionals.

## Steps

1. Create a function named `checkCredentials` that takes two parameters - `username` and `password`.
```javascript
function checkCredentials(username, password) {
```

2. Inside the function, create an `if` statement that checks if the given `username` is equal to `'admin'` and the given `password` is equal to `'secret'`.
```javascript
  if (username === 'admin' && password === 'secret') {
```

3. If the credentials are correct, use `console.log` to output the message `'Logged in successfully'`.
```javascript
    console.log('Logged in successfully');
  }
```

4. Create an `else` statement for incorrect credentials.
```javascript
  else {
```

5. Inside the `else` statement, use `console.log` to output the message `'Wrong username or password'`.
```javascript
    console.log('Wrong username or password');
  }
}
```

6. Prompt the user to enter their username and assign the input to a variable named `enteredUsername`.
```javascript
const enteredUsername = prompt('Enter your username:');
```

7. Prompt the user to enter their password and assign the input to a variable named `enteredPassword`.
```javascript
const enteredPassword = prompt('Enter your password:');
```

8. Call the `checkCredentials` function with `enteredUsername` and `enteredPassword` as arguments.
```javascript
checkCredentials(enteredUsername, enteredPassword);
```

9. Now run the code and try different combinations of usernames and passwords to see the corresponding outputs.

Output 1:
```
Enter your username: > admin
Enter your password: > secret
Logged in successfully
```
Output 2:
```
Enter your username: > user
Enter your password: > password
Wrong username or password
```

<details>
<summary>Full Code</summary>

```javascript
function checkCredentials(username, password) {
  if (username === 'admin' && password === 'secret') {
    console.log('Logged in successfully');
  } else {
    console.log('Wrong username or password');
  }
}

const enteredUsername = prompt('Enter your username:');
const enteredPassword = prompt('Enter your password:');
checkCredentials(enteredUsername, enteredPassword);
```

</details>
