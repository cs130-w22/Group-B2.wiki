# How our application work

Main Dependencies for this application
  * AWS Dynamo DB
    * Table data structure in the cloud
  * AWS S3 Bucket
    * File upload and download cloud service
  * Google Maps
    * API to make Google Maps with our custom markers

This sectio, however, will talk about AWS Dynamo DB mostly, since our application use this the most. This is web service that allow us to store all infomation in the cloud. Dynamo DB is like hash maps in many programming languages data structure, except tables do not need to have a predefined attributes. Below is a screenshot of our tables in AWS console we have for this application.
![alt text](https://github.com/cs130-w22/Group-B2/blob/main/img/dynamodb.png "Dynamo DB Table in AWS Console")

Below are all the tables and its attributes we use for this application
* `ProductCatalog`: A table of all product posts
  * Attributes
  ```
  {
      ProductID (String): Primary Key, product ID,
      Product (String): Product's name,
      ProductType (String): Type of the product,
      UserID (String): Seller's ID,
      SellerName (String): Seller's name,
      ImageID (String): Image ID of the product,
      ImageURL (String): Image URL to be attached to HTML img tag
      Cost (String): Product's cost,
      Location (String): Location of the product,
      Description (String): Description of the product,
      IsBought (String ["Yes", "No"]): A flag to signify if the item is bought or not
  }
  ```
* `UserCred`: A table of all user's credentials
  * Attributes
  ```
  {
      Email (String): Primary Key, user's email or also known as username,
      UserID (String): User's ID,
      Password (String): User's password
  }
  ```
* `UserInformation`: A table of all user's information
  * Attributes
  ```
  {
      UserID (String): Primary Key, user's ID,
      FirstName (String): User's first name,
      LastName (String): User's last name,
      Email (String): User's email,
      PhoneNumber (String): User's phone number,
      Address (String): User's address,
      ListofProductIDSelling (List[String]): List of products selling,
      ListofProductIDSold (List[String]): List of products sold,
      Wishlist (List[String]): List of product IDs in wishlist
  }
  ```
* `Wishlist`: A table of all users who added the product in their wishlist
  * Attributes
  ```
  {
      ProductID (String): Primary Key, product's ID,
      ListOfUsers (List[String]): List of user IDs that has the associated product
  }
  ```

Our application is based on CQRS strutural pattern. Whenever the user wants to get infomation, it will ask a read request to the database. Likewise, if the user wants to change something, such creating account, creating post, updating wishlist, etc., it will ask a write request to the database.

With this structural pattern, all these read and writes will be called by certain tasks. Thus, our main application is based on Facade design pattern. Whenever someone wants to create a post, we have to write to the database more than one table. Thus, a bunch of tasks is needed for most of actions.

Below are a few actions and the order of what happens when it gets triggered

* When a user creates an account
  1. Create user entry into user information table
  2. Create user credentials into user cred table
* When a user creates a post
  1. Get user information to extract name
  2. Get S3 Presigned URL and upload image to bucket
  3. Create new entry and write to Product Catalog Table
  4. Create Product Wishlist Watch
  5. Add product ID to user's selling product list
* When a user wants to add a product to their wishlist
  1. Get the current wishlist from user's information table
  2. Get the current wishlist watch from wishlist table
  3. Add product ID to their wishlist and update that to the user's entry
  4. Add user's ID to the wishlist watch and update that to the table
* When a user wants to use the map feature
  1. Scan all product entry from the product catalog table
  2. Generate the map, for each product
    1. Create a marker, attaching its information and a link to that post description
  3. Add that map into the HTML tag