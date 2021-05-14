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
bcrypt.gensalt();

    3.3 Hash the password <br />
bcrypt.hash();

    3.4 Load hash from your password DB. <br />
bcrypt.compare();