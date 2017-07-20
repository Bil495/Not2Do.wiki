<a name="login"></a>
**Login**
----
  Returns a token for the user.

* **URL**

  /api/v1/login

* **Method:**

  `POST`

* **Data Params**

    ```javascript
    {
        username : [string],
        password : [alphanumeric]
    }
  ```

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ username: "johndoe", token : "abcsd832bdf3", error: false }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: true, error_msg : "Username doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error: true, error_msg : "Wrong password" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/v1/login",
      data: { username: username, password: pass},
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```