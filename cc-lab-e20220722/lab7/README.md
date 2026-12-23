# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** LO BUNLEANG
- **Student ID:** e20220722
- **Learner Lab user name:** voclabs/user5624074=LO_BUNLEANG
- **Date completed:** 23 December 2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

Created the `Fruits` DynamoDB table in the `us-east-1` region with the following configuration:

- Partition key: `Name` (String)
- Sort key: `Color` (String)
- Capacity mode: On-demand
- Table status: Active

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

Populated the table using Python and the AWS SDK (boto3).

| Name | Color | Flavor |
|---|---|---|
| Apple | Green | Sour |
| Apple | Red | Sweet |
| Lemon | Yellow | Sour |

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

Created a Regional REST API named `FruitsAPI` with two endpoints:

| Method | Resource | DynamoDB action |
|---|---|---|
| POST | `/fruit` | PutItem |
| GET | `/fruit/{name}` | GetItem |

Both methods integrate directly with DynamoDB using the IAM LabRole.

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

The mapping template transforms the path parameter `name` and query parameter `color` into the JSON structure required by DynamoDB's GetItem operation.

## 5. POST /fruit

![CloudShell POST response and GET verification for green Grapes](images/05-post-request.png)

Successfully added a new fruit using `add_fruit.py`.

Request payload:

```json
{
    "name": "Grapes",
    "color": "Green",
    "flavor": "Sour"
}
```

The POST operation returned an empty JSON object `{}`. A subsequent GET request successfully retrieved the newly inserted Grapes item.

## 6. GET /fruit/{name}

![CloudShell GET response for a red Apple](images/06-get-request.png)

Successfully retrieved an item using `get_fruit.py`.

Request:

```http
GET /fruit/Apple?color=Red
```

Response:

```json
{
    "Item": {
        "Flavor": {
            "S": "Sweet"
        },
        "Name": {
            "S": "Apple"
        },
        "Color": {
            "S": "Red"
        }
    }
}
```

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

Successfully deployed FruitsAPI to the `v1` stage.

**Invoke URL:**

```text
https://iag4cqxt1b.execute-api.us-east-1.amazonaws.com/v1
```

## Scripts

- `populate_table.py` loaded the initial fruit items.
- `get_fruit.py` retrieved the red Apple by name and color.
- `add_fruit.py` added green Grapes and retrieved the item to verify the write.

---

## Questions

### 1. Apple / Red and Apple / Green are two separate items. Why does DynamoDB accept two items with the same Name?

The key combines `Name` and `Color`, so red and green apples have different keys.

### 2. Your API's GET method sends a POST request to DynamoDB. Explain why.

API Gateway sends a POST because DynamoDB’s `GetItem` expects the key in the request body.

### 3. What does a mapping template do?

It converts the path and query parameters into the DynamoDB key.

### 4. What happened when you called GET /fruit/Apple without the color parameter? Why?

The API returned HTTP 200 with a `ValidationException` because DynamoDB rejected the empty `Color` key.

### 5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

There’s no server to manage, but complex business logic is harder to implement.

## Problems and how I solved them

While configuring the POST integration request, I accidentally added the POST mapping template to the GET method.

I corrected this by separating the mapping templates into their respective methods:

- GET uses GetItem with the Key structure.
- POST uses PutItem with the Item structure.

After deploying the API, I verified both methods using Python scripts in AWS CloudShell.

## AI note

I used ChatGPT to help configure API Gateway, create mapping templates, and prepare Python testing scripts.

I verified the suggestions by executing the scripts in AWS CloudShell and checking the returned DynamoDB items. Both GET and POST operations worked successfully.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
