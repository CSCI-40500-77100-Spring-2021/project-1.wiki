### The security/privacy feature you added.

We implemented the Node Package **bcrypt**.

https://www.npmjs.com/package/bcrypt <br />
_A library to help you hash passwords._

### How you implemented the new security/privacy feature.

We implemented bcrypt by creating a /signup route in our project. 
1. First our application checks if the following fields are filled out:
    * First Name
    * Last Name 
    * Email
    * Password
2. It also checks if the user is already in our DB 
3. If not, we are hashing the password and storing that value. 
    
    3.1 Define variables <br />
const bcrypt = require('bcrypt'); <br />
const saltRounds = 10;

    3.2  Create a salt <br />
using bcrypt.gensalt() Next, we set the saltRounds value. The higher the saltRounds value, the more time the hashing algorithm takes. You want to select a number that is high enough to prevent attacks, but not slower than potential user patience. In this example, we use the default value, 10.


    3.3 Hash the password <br />
bcrypt.hash(); Is used to hash the passwords, it takes in the salt and password as parameters

    3.4 Load hash from your password DB. <br />
bcrypt.compare(); Is a function that compares the stored salted password with the user given unsalted passowrd.

Examples
![successful_login](https://github.com/CSCI-40500-77100-Spring-2021/project-1/blob/masterMERN/READMEassets/rightpassword.jpg?raw=true)
![unsuccessful_login](https://github.com/CSCI-40500-77100-Spring-2021/project-1/blob/masterMERN/READMEassets/wrongpassword.jpg?raw=true)
