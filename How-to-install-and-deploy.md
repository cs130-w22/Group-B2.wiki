# How to install and deploy

These are the steps on how to run this application locally. Make sure you have the newest version of Node.js installed.
1. Create your own AWS account (make sure you are in `us-west-1`, or at least in a region you want to work on)
    1. Create 4 tables called in Dynamo DB
        1. `ProductCatalog` with primary key `ProductID (String)`
            * Added Index by going into the catalog, look for "Index" tab, and find "Create Index", and create an index called `ProductType-index`
        2. `UserCred` with primary key `Email (String)`
        3. `UserInformation` with primary key `UserID (String)`
        4. `Wishlist` with primary key `ProductID (String)`
    2. Create an S3 Buckets called `cs130-bucket`
    3. Create an IAM Role in AWS that has access to Dynamo and S3
        * There are two credentials you need to save from this role. Put those down in a file so you wont forget.
    4. Add these credentials in `cs130-bucket`
        * Bucket policy
        ```
        {
            "Version": "2012-10-17",
            "Id": "Policy1645589243219",
            "Statement": [
                {
                    "Sid": "Stmt1645589242328",
                    "Effect": "Allow",
                    "Principal": "*",
                    "Action": "s3:*",
                    "Resource": "arn:aws:s3:::cs130-bucket/*"
                }
            ]
        }
        ```
        * CORS Policy
        ```
        [
            {
                "AllowedHeaders": [
                    "*"
                ],
                "AllowedMethods": [
                    "HEAD",
                    "GET",
                    "PUT",
                    "POST",
                    "DELETE"
                ],
                "AllowedOrigins": [
                    "*"
                ],
                "ExposeHeaders": []
            }
        ]
        ```
    5. Enable ACL in S3 Bucket
2. Create a role in Google Maps and save the API key somewhere so you won't forget
3. Clone this repository
4. Change directory into the repository
5. Create directory in root called `bundle`
6. Create `.env` file in root with the following content
    ```
    REGION=us-west-1
    ACCESS_ID=XXXXX
    ACCESS_KEY=XXXXX
    ENDPOINT=https://dynamodb.us-west-1.amazonaws.com
    MAPS_KEY=XXXXX
    ```
7. Run command `npm install`
    * This should create a folder called `node_modules` and should not fail when finished
8. Run command `npm run build`
    * If no errors come out when finished, there should be all the bundle files in the bundle folder
9. Open up `loginPage.html` and you have successfully installed and deployed this application locally and can start testing!