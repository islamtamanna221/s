# System Testing Report

## 2. Test Cases

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| b1a70d | Health Check | `/_internal/health` | Postman environment is configured with valid Base URL and API key. | Send a GET request to `/_internal/health`. | 200 OK | 200 OK | Pass |
| 86d98f | Admin Login with Valid Credentials | `/auth/login` | Valid Admin credentials are available. | Send a POST request to `/auth/login` with valid Admin email and password. | 200 OK | 200 OK | Pass |
| 2db1cf | Get Logged-in User Information | `/me` | Admin is successfully logged in and JWT token is available. | Send a GET request to `/me` with a valid Bearer token. | 200 OK | 200 OK | Pass |
# System Testing Report

## 2. Test Cases

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 65e50c | Access User Information Without Token | `/me` | Valid Base URL and API key are configured. | Send a GET request to `/me` without an Authorization header. | 401 Unauthorized | 401 Unauthorized | Pass |
| 90bb98 | Login with Wrong Password | `/auth/login` | Admin email is available. | Send a POST request to `/auth/login` with the correct email and an incorrect password. | 401 Unauthorized | 401 Unauthorized | Pass |
| 0ca48f | Login Without Password | `/auth/login` | Admin email is available. | Send a POST request to `/auth/login` without the password field. | 400 Bad Request | 400 Bad Request | Pass |
| 5d74d8 | Login Without Email | `/auth/login` | Admin password is available. | Send a POST request to `/auth/login` without the email field. | 400 Bad Request | 400 Bad Request | Pass |
| 7b009e | Register Customer with Valid Information | `/auth/register` | Valid Base URL and API key are configured in Postman. | Send a POST request to `/auth/register` with valid name, unique email, valid phone number, password, PIN and customer role. | 201 Created. A new customer account should be created successfully. | 201 Created. Customer Mina Rahman was created with active status and unverified KYC status. | Pass |
| 0e03cd | Registration with Missing Password | `/auth/register` | Valid Base URL and API key are configured in Postman. | Send a POST request to `/auth/register` without providing the password field. | 400 Bad Request. The API should reject the registration request and return a missing required fields error. | 400 Bad Request. The API returned `name, email, phone, password, pin and role are required`. | Pass |
| 9f2ba7 | Register User with Invalid Role | `/auth/register` | Valid Base URL and STQA API key are configured in Postman. | 1. Open the `Register User (Invalid Role)` request.<br>2. Select `POST /auth/register`.<br>3. Provide valid name, unique email, phone number, password and PIN.<br>4. Set the role to `admin`.<br>5. Send the request. | 400 Bad Request. The API should reject the registration because `admin` is not an allowed registration role. | 400 Bad Request. The API returned `role must be one of customer, agent, merchant`. | Pass |
| 93aaec | Register Customer with Invalid PIN | `/auth/register` | Valid Base URL and STQA API key are configured in Postman. | 1. Open the `Register Customer (Invalid PIN)` request.<br>2. Select `POST /auth/register`.<br>3. Provide valid name, unique email, phone number and password.<br>4. Enter a 4-digit PIN: `1234`.<br>5. Set the role to `customer`.<br>6. Send the request. | 400 Bad Request. The API should reject the registration because the PIN must contain exactly 5 digits. | 400 Bad Request. The API returned `PIN must be exactly 5 digits`. | Pass |
| 06204a | Register Customer with Existing Email | `/auth/register` | A customer account with email `mina20261210@example.com` already exists. | 1. Open the `Register Customer (Duplicate Email)` request.<br>2. Select `POST /auth/register`.<br>3. Enter the previously registered email.<br>4. Provide a new valid phone number and other valid registration details.<br>5. Send the request. | 409 Conflict. The API should reject registration because the email is already registered. | 409 Conflict. The API returned `Email already in use`. | Pass |
| c080bd | Register Customer with Existing Phone Number | `/auth/register` | A customer account with phone number `01987654621` already exists. | 1. Open the `14 - Register Customer (Duplicate Phone)` request.<br>2. Select `POST /auth/register`.<br>3. Enter a new unique email address.<br>4. Enter the previously registered phone number.<br>5. Provide valid name, password, PIN and role.<br>6. Send the request. | 409 Conflict. The API should reject registration because the phone number is already registered. | 409 Conflict. The API returned `Phone already in use`. | Pass |
| c8a5ef | Register Agent with Valid Data | `/auth/register` | Valid Base URL and STQA API key are configured in Postman. | 1. Open the `15 - Register Agent (Valid Data)` request.<br>2. Select `POST /auth/register`.<br>3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN.<br>4. Set the role to `agent`.<br>5. Send the request. | 201 Created. The API should successfully register a new agent account. | 201 Created. The API created the agent account and returned role `agent`, status `active` and KYC status `unverified`. | Pass |
| 0a7fc9 | Register Merchant with Valid Data | `/auth/register` | Valid Base URL and STQA API key are configured in Postman. | 1. Open the `16 - Register Merchant (Valid Data)` request.<br>2. Select `POST /auth/register`.<br>3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN.<br>4. Set the role to `merchant`.<br>5. Send the request. | 201 Created. The API should successfully register a new merchant account. | 201 Created. The API created the merchant account and returned role `merchant`, status `active` and KYC status `unverified`. | Pass |
| 61801e | Change Customer PIN with Valid Credentials | `/me/pin` | Customer account exists, customer is logged in, and a valid JWT token is configured. | 1. Open the `Change Customer PIN` request.<br>2. Select `POST /me/pin`.<br>3. Set Authorization type to Bearer Token.<br>4. Provide the customer's JWT token.<br>5. Enter the correct current PIN: `12345`.<br>6. Enter a new 5-digit PIN: `54321`.<br>7. Send the request. | 200 OK. The API should successfully change the customer's PIN and return `{"status":"pin changed"}`. | 200 OK. The API returned `{"status":"pin changed"}`. | Pass |
| e1d3f8 | Change PIN Using Incorrect Current PIN | `/me/pin` | Customer is logged in with a valid JWT token. The current PIN is `54321`. | 1. Open the `19 - Change PIN (Incorrect Current PIN)` request.<br>2. Select `POST /me/pin`.<br>3. Set Authorization type to Bearer Token.<br>4. Provide the customer's JWT token.<br>5. Enter an incorrect current PIN: `11111`.<br>6. Enter a new PIN: `67890`.<br>7. Send the request. | 401 Unauthorized. The API should reject the PIN change request because the current PIN is incorrect. | 401 Unauthorized. The API returned `Incorrect PIN`. | Pass |
| d93bd9 | Change PIN with Same Current and New PIN | `/me/pin` | Customer is logged in with a valid JWT token. The current PIN is `54321`. | 1. Open the `20 - Change PIN (Same Current and New PIN)` request.<br>2. Select `POST /me/pin`.<br>3. Set Authorization type to Bearer Token.<br>4. Provide the customer's JWT token.<br>5. Enter the current PIN: `54321`.<br>6. Enter the same value as the new PIN: `54321`.<br>7. Send the request. | 400 Bad Request. The API should reject the request because the new PIN must be different from the current PIN. | 400 Bad Request. The API returned `New PIN must be different from the current PIN`. | Pass |
| f98b89 | Change PIN (Invalid New PIN Length) | — | — | — | 400. `PIN must be exactly 5 digits` | 400. `PIN must be exactly 5 digits` | Pass |
| ff8b65 | Change PIN (Missing New PIN) | — | — | — | 400. `currentPin and newPin are required` | 400. `currentPin and newPin are required` | Pass |
| ae52ea | Change PIN (Missing Current PIN) | — | — | — | 400. `currentPin and newPin are required` | 400. `currentPin and newPin are required` | Pass |
| 72a2d810 | Retrieve Customer Wallet Details | `/wallet` | Customer is registered.<br>Customer is logged in with a valid authentication token. | 1. Send a GET request to `/wallet`.<br>2. Include the customer Bearer token in the Authorization header.<br>3. Include the `X-STQA-Key` header.<br>4. Send the request. | 200 OK. API should successfully return the customer's wallet balance, tier, KYC status, transaction limits, and usage information. | 200 OK. API successfully returned the customer's wallet information:<br>Balance: 0 poisha<br>Tier: BASIC<br>KYC Status: unverified<br>Per Transaction Limit: 500000 poisha<br>Daily Limit: 1000000 poisha<br>Monthly Limit: 3000000 poisha<br>Maximum Balance: 2500000 poisha<br>Daily Used: 0 poisha<br>Monthly Used: 0 poisha | Pass |
| 9f3774 | Retrieve Customer Wallet Without Authentication | `/wallet` | Customer account is registered.<br>No Bearer Token is provided. | 1. Send a GET request to `/wallet`.<br>2. Set Authorization to No Auth.<br>3. Include the `X-STQA-Key` header.<br>4. Send the request. | 401 Unauthorized. API should reject the request and return the error message `Missing token`. | 401 Unauthorized. API returned `Missing token` because no authentication token was provided. | Pass |
| f2c789 | Access Wallet Using Admin Account | `/wallet` | Admin account is available in the test environment.<br>Admin is logged in with a valid authentication token. | 1. Send a GET request to `/wallet`.<br>2. Set Authorization to Bearer Token.<br>3. Provide the Admin authentication token (`{{authToken}}`).<br>4. Include the `X-STQA-Key` header.<br>5. Send the request. | 403 Forbidden. API should reject the Admin account's wallet request and return `Admin accounts do not have a wallet`. | 403 Forbidden. API returned `Admin accounts do not have a wallet` with HTTP status 403. | Pass |
| — | Retrieve Customer Wallet Statement | `/wallet/statement` | Customer is registered.<br>Customer is logged in with a valid authentication token. | 1. Send a GET request to `/wallet/statement`.<br>2. Include the customer Bearer token in the Authorization header.<br>3. Include the `X-STQA-Key` header.<br>4. Send the request. | 200 OK. API should successfully return the customer's wallet ledger entries in an array. | 200 OK. API returned an empty array (`[]`) because no wallet transactions had been recorded. | Pass |
| 0c17c6 | Retrieve Customer Wallet Statement Without Authentication | `/wallet/statement` | Customer account is registered.<br>No Bearer Token is provided. | 1. Send a GET request to `/wallet/statement`.<br>2. Set Authorization to No Auth.<br>3. Include the `X-STQA-Key` header.<br>4. Send the request. | 401 Unauthorized. API should reject the request and return the error message `Missing token`. | 401 Unauthorized. API returned `Missing token` because no authentication token was provided. | Pass |
| 5c4e38 | Get Wallet Statement (Admin Account) | — | — | — | 403 Forbidden | 403 Forbidden. Error: `Admin accounts do not have a wallet`.<br>Request ID: `7631e081-7aa9-44e4-8e3d-b0e7555c4e38` | Pass |
| — | Get Customer Transactions | `GET /transactions` | Customer must be logged in with a valid JWT token. | 1. Set the Customer JWT token in the Authorization header.<br>2. Send a GET request to `/transactions`.<br>3. Check the response status and response body. | 200 OK. The API should return an array containing the transactions in which the customer is involved. | 200 OK. The API returned an empty array (`[]`) because no transactions were available for this customer. | Pass |
| 3bd55 | Get Customer Transactions (Missing Token) | `/transactions` | — | — | 401 Unauthorized | 401 Unauthorized. Error: `Missing token` | Pass |
| b51c33 | Get Customer Transactions (Invalid Sort Parameter) | `/transactions?sort_by=invalid` | Customer must be logged in with a valid JWT token. | 1. Set the Customer JWT token in the Authorization header.<br>2. Set the query parameter `sort_by` to `invalid`.<br>3. Send a GET request to `/transactions`.<br>4. Check the response status and error message. | 400 Bad Request. The API should reject the invalid sort parameter and return an appropriate error message. | 400 Bad Request. The API returned `sort_by must be asc or desc`. | Pass |
# System Testing Report

## 2. Test Cases

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| — | Get Customer Transactions (Valid Sort Parameter) | `GET /transactions?sort_by=asc` | Customer must be logged in with a valid JWT token. | 1. Set the Customer JWT token in the Authorization header.<br>2. Set the query parameter `sort_by` to `asc`.<br>3. Send a GET request to `/transactions`.<br>4. Check the response status and response body. | 200 OK. The API should return the customer's transaction list sorted in ascending order. | 200 OK. The API returned an empty array `[]`. No transactions were available for this customer. | Pass |
| — | Get Customer Transactions (Valid Filter Field) | `/transactions` | — | Set `filter_field=type` and `filter_value=send`. | 200 OK | 200 OK. Response: `[]`. Test Results: 3/3 Passed. | Pass |
| — | Get Transactions (Admin Account) | `/transactions` | Admin account is used. | Send a GET request to `/transactions` using the Admin account. | 200 OK | 200 OK. Response: `[]`. Test Results: 3/3 Passed. | Pass |
| e19a38 | Load Agent Float | `POST /admin/agents/:id/float` | Admin must be logged in, and the target agent must be registered. | 1. Set the Admin JWT token in the Authorization header.<br>2. Provide the registered Agent ID in the endpoint URL.<br>3. Set the amount to 500000 poisha.<br>4. Send a POST request to load the agent's float.<br>5. Check the response status and transaction details. | 201 Created. The API should create a float_load transaction and credit the agent's wallet. | 201 Created. The API created a completed float_load transaction for 500000 poisha.<br>Transaction ID: `a3b68fb9-5ddd-47d8-ad57-bcc76c3108ab`<br>Request ID: `df5753a1-b681-4845-888f-b9937ee19a38` | Pass |
| a1064a | Login Agent | `POST /auth/login` | Agent must be registered with valid login credentials. | 1. Provide the registered agent email and password.<br>2. Send a POST request to `/auth/login`.<br>3. Check the response status and token. | 200 OK. The API should authenticate the agent and return a JWT token. | 200 OK. The API successfully authenticated the agent and returned a JWT token.<br>Request ID: `9f878609-065a-46dc-823b-0d4a3aa1064a` | Pass |
| bf6a55 | Agent Cash-in | `POST /transactions/cash-in` | Agent must be logged in with a valid JWT token and have sufficient float balance. Customer must be registered. | 1. Set the Agent JWT token in the Authorization header.<br>2. Provide the registered customer's phone number.<br>3. Enter the amount as 100000 poisha.<br>4. Enter the agent's valid PIN.<br>5. Provide an Idempotency-Key header.<br>6. Send a POST request to `/transactions/cash-in`. | 201 Created. The API should create a completed cash-in transaction, debit the agent's wallet, credit the customer's wallet, and calculate the agent commission. | 201 Created. The API created a completed cash-in transaction for 100000 poisha. The agent received a commission of 500 poisha.<br>Transaction ID: `1ce520c1-906f-4c61-ac82-203fc0a1bf2a`<br>Request ID: `84341b44-e7cf-4c0b-b7bc-af6fe5bf6a55` | Pass |
| b8d89e | Get Transaction by ID | `GET /transactions/:id` | Customer must be logged in, and the transaction must exist and involve that customer. | 1. Set the Customer JWT token in the Authorization header.<br>2. Provide the valid Transaction ID in the URL.<br>3. Send a GET request to `/transactions/:id`.<br>4. Check the transaction details, ledger entries, and timeline. | 200 OK. The API should return the full transaction object with ledger entries visible to the requester and a chronological timeline. | 200 OK. The API returned the completed cash-in transaction with one customer ledger entry and one timeline event.<br>Transaction ID: `1ce520c1-906f-4c61-ac82-203fc0a1bf2a`<br>Request ID: `84d8342-bd6f-49ce-bd3f-df19f4b8d89e` | Pass |
| b413f8 | Get Transaction by ID (Missing Token) | `GET /transactions/:id` | — | Send a GET request without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Error: `Missing token`.<br>Request ID: `cd0b6d11-9a38-460a-838c-15d2e7b413f8` | Pass |
| 7db4f3 | Get Transaction by ID (Not Found) | `GET /transactions/:id` | — | Send a GET request using a non-existing Transaction ID. | 404 Not Found | 404 Not Found. Error: `Transaction not found`.<br>Request ID: `33759ee9-36dd-4c34-9f5c-f309a77db4f3` | Pass |
| b4cb93 | Login Merchant | `POST /auth/login` | — | Send a POST request to `/auth/login` with Merchant login credentials. | 200 OK | 200 OK.<br>Request ID: `52841ea4-61d3-4f9c-b94a-2e3f47b4cb93`.<br>Token Variable: `merchantToken` | Pass |
| — | Get Transaction Timeline (Admin Account) | `GET /transactions/:id/timeline` | Admin account is used. | Send a GET request to retrieve the transaction timeline using the Admin account. | 200 OK | 200 OK. Response: Timeline array. Event: `completed`. Test Results: Passed. | Pass |
| 1c5627 | Get Transaction Timeline (Not Found) | `GET /transactions/00000000-0000-0000-0000-000000000000/timeline` | Customer is logged in with a valid token. | 1. Send a GET request to `/transactions/00000000-0000-0000-0000-000000000000/timeline`.<br>2. Include the customer Bearer token and X-STQA-Key header. | 404 Not Found. Transaction not found error. | 404 Not Found. `Transaction not found`. | Pass |
| — | Get Wallet Statement (Filter by Transaction ID) | `GET /wallet/statement` | — | Send a GET request to filter the wallet statement by Transaction ID. | 200 OK | 200 OK.<br>Transaction Type: `cash_in`<br>Direction: `credit`<br>Amount: 100000 poisha<br>Test Results: 3/3 Passed. | Pass |
| — | Get Wallet Statement (Valid Sort Parameter) | `GET /wallet/statement` | — | Send a GET request with the valid sort parameter `asc`. | 200 OK | 200 OK. Response: Ledger Entry Array. Sorting: Ascending (`asc`). | Pass |
| 9a13e5 | Get Wallet Statement (Invalid Sort Parameter) | `GET /wallet/statement` | — | Send a GET request with an invalid sort parameter. | 400 Bad Request | 400 Bad Request. Error: `sort_by must be asc or desc`.<br>Request ID: `9ba495d9-95c3-4d57-88f5-70ae0d9a13e5`.<br>Test Results: 2/2 Passed. | Pass |
| 8f9e41 | Get Wallet Statement (Missing Filter Value) | `GET /wallet/statement` | — | Send a GET request with a missing filter value. | 400 Bad Request | 400 Bad Request. Error: `filter_field and filter_value must be provided together`.<br>Request ID: `f994ce60-e2a0-444b-8bfe-0b19178f9e41`.<br>Test Results: 2/2 Passed. | Pass |
| — | Get Wallet Statement (Descending Sort) | `GET /wallet/statement` | — | Send a GET request with the sort parameter `desc`. | 200 OK | 200 OK. Response: Array. Sort Parameter: `desc`. | Pass |

# System Testing Report

## 2. Test Cases

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| — | Get Wallet Statement (Invalid Filter Value) | `GET /wallet/statement` | — | Send a GET request with an invalid filter value. | 200 OK. Expected Response: Empty Array `[]`. | — | Pass |
| 1fce4c | Get Wallet Statement (Admin Account) | `GET /wallet/statement` | Admin account is used. | Send a GET request to `/wallet/statement` using the Admin account. | 403 Forbidden | 403 Forbidden. Error: `Admin accounts do not have a wallet`.<br>Request ID: `ba2f67c6-c0db-4e31-a70b-d2e7f81fce4c`.<br>Test Results: 2/2 Passed. | Pass |
| 12f4a2 | Get Customer Wallet (After Cash-in) | `GET /wallet` | Customer has completed a cash-in transaction. | Send a GET request to `/wallet` using the Customer account. | 200 OK | 200 OK.<br>Customer Balance: 100000 poisha<br>Tier: BASIC<br>KYC Status: unverified<br>Daily Usage: 0<br>Monthly Usage: 0<br>Request ID: `a156e2cb-68b2-4ce7-ae28-5a16eb12f4a2` | Pass |
| df2f23 | Get Customer Wallet (Invalid Token) | `GET /wallet` | Invalid authentication token is provided. | Send a GET request to `/wallet` using an invalid token. | 401 Unauthorized | 401. Test Results: Passed. | Pass |
| c81918 | Get Agent Wallet | `GET /wallet` | Agent account is available. | Send a GET request to `/wallet` using the Agent account. | 200 OK | 200 OK.<br>Agent Balance: 400500 poisha<br>Tier: BASIC<br>KYC Status: unverified<br>Max Balance: null<br>Request ID: `2031c965-15d1-4d33-9546-f7fbebc81918` | Pass |
| 2b7136 | Get Merchant Wallet | `GET /wallet` | Merchant account is available. | Send a GET request to `/wallet` using the Merchant account. | 200 OK | 200 OK.<br>Merchant Balance: 0 poisha<br>Tier: BASIC<br>KYC Status: unverified<br>Max Balance: null<br>Request ID: `62ffe5b3-41f3-4f22-9c96-351e712b7136`<br>Test Results: Passed. | Pass |
| — | Get Wallet Statement (Agent Account) | `GET /wallet/statement` | Agent account is used. | Send a GET request to `/wallet/statement` using the Agent account. | 200 OK | 200 OK. Ledger Entries: 3. Test Results: 3/3 Passed. | — |
| — | Get Wallet Statement (Merchant Account) | `GET /wallet/statement` | Merchant account is used. | Send a GET request to `/wallet/statement` using the Merchant account. | 200 OK | 200 OK. Response: `[]`. Test Results: 3/3 Passed. | Pass |
| 716758 | Get Wallet Statement (Invalid Token) | `GET /wallet/statement` | Invalid authentication token is provided. | Send a GET request to `/wallet/statement` using an invalid token. | 401 Unauthorized | 401. Actual Error: `Missing token`.<br>Request ID: `716758`.<br>Test Results: 2/2 Passed. | Inconclusive |
| — | Get Customer Transactions (After Cash-in) | `GET /transactions` | Customer has completed a cash-in transaction. | Send a GET request to `/transactions` using the Customer account. | 200 OK | 200 OK.<br>Transaction Type: `cash_in`<br>Transaction Status: `completed`<br>Amount: 100000 poisha<br>Fee: 0<br>Agent Commission: 500 poisha<br>Test Results: Passed. | Pass |
| — | Get Agent Transactions | `GET /transactions` | Agent account is used. | Send a GET request to `/transactions` using the Agent account. | 200 OK | 200 OK.<br>Total Transactions: 2<br>Cash-in: 100000 poisha<br>Float Load: 500000 poisha<br>Agent Commission: 500 poisha<br>Test Results: Passed. | Pass |
| — | Get Merchant Transactions | `GET /transactions` | Merchant account is used. | Send a GET request to `/transactions` using the Merchant account. | 200 OK | 200 OK. Response: Empty Array `[]`. Test Results: 3/3 Passed. | Pass |
| 988f20 | Get Transactions (Invalid Sort Parameter) | `GET /transactions` | — | Send a GET request with an invalid sort parameter. | 400 Bad Request | 400 Bad Request. Error: `sort_by must be asc or desc`.<br>Request ID: `d9ea3dd4-562d-4fda-8c9f-99688f798f20`.<br>Test Results: 2/2 Passed. | Pass |
| f45fcc | Get Transactions (Missing Filter Value) | `GET /transactions` | — | Send a GET request with a missing filter value. | 400 Bad Request | 400 Bad Request. Error: `filter_field and filter_value must be provided together`.<br>Request ID: `ef4cda9f-ae41-4bf3-98bc-af6151f45fcc`.<br>Test Results: 2/2 Passed. | Pass |
| — | Get Transactions (Valid Filter Field) | `GET /transactions` | — | Send a GET request with a valid filter field. | 200 OK | 200 OK. Response: Transaction Array.<br>Transaction Type: `cash_in`<br>Transaction Amount: 100000 poisha<br>Transaction Status: `completed` | Pass |
| — | Get Transactions (Valid Descending Sort) | `GET /transactions` | — | Send a GET request with the sort parameter `desc`. | 200 OK | 200 OK. Response: Transaction Array. Sort Parameter: `desc`. Test Results: Passed. | Pass |
| — | Get Transactions (Valid Ascending Sort) | `GET /transactions` | — | Send a GET request with the sort parameter `asc`. | 200 OK | 200 OK.<br>Sort Parameter: `asc`<br>Transaction Type: `cash_in`<br>Transaction Status: `completed`<br>Test Results: Passed. | Pass |
| — | Get Transactions (Valid Filter by Amount) | `GET /transactions` | — | Send a GET request with filter field `amount` and filter value `100000`. | 200 OK | 200 OK.<br>Filter Field: `amount`<br>Filter Value: 100000 poisha<br>Transaction Type: `cash_in`<br>Test Results: 3/3 Passed. | Pass |
| 47e634 | Get Transaction by ID (Customer Account) | `GET /transactions/:id` | Customer account is used. | Send a GET request to retrieve the transaction by ID using the Customer account. | 200 OK | 200 OK.<br>Transaction Type: `cash_in`<br>Transaction Status: `completed`<br>Amount: 100000 poisha<br>Ledger Entries: 1<br>Timeline Events: 1<br>Request ID: `15b9a6b2-7337-4e45-ae8a-fd63c247e634` | Pass |
| 398572 | Get Transaction by ID (Agent Account) | `GET /transactions/:id` | Agent account is used. | Send a GET request to retrieve the transaction by ID using the Agent account. | 200 OK | 200 OK.<br>Transaction Type: `cash_in`<br>Amount: 100000 poisha<br>Agent Debit: 100000 poisha<br>Agent Commission: 500 poisha<br>Ledger Entries: 2<br>Timeline Events: 1<br>Request ID: `d497c953-5221-468c-95da-eaa29d398572` | Pass |
| 8909f | Get Transaction by ID (Admin Account) | `GET /transactions/:id` | Admin account is used. | Send a GET request to retrieve the transaction by ID using the Admin account. | 200 OK | 200 OK.<br>Transaction Type: `cash_in`<br>Transaction Status: `completed`<br>Amount: 100000 poisha (৳1,000)<br>Ledger Entries: 4<br>Timeline Events: 1<br>Request ID: `eee0ab96-d4e9-4ebf-8718-d1bc1588909f`<br>Test Results: Passed. | Pass |
| — | Get Transaction Timeline (Agent Account) | `GET /transactions/:id/timeline` | Agent account is used. | Send a GET request to retrieve the transaction timeline using the Agent account. | 200 OK | 200 OK.<br>Timeline Events: 1<br>Event: `completed`<br>Actor Role: `agent`<br>Test Results: 3/3 | Pass |
| — | Get Transaction Timeline (Admin Account) | `GET /transactions/:id/timeline` | Admin account is used. | Send a GET request to retrieve the transaction timeline using the Admin account. | 200 OK | 200 OK.<br>Timeline Events: 1<br>Event: `completed`<br>Actor Role: `agent`<br>Test Results: 3/3 Passed. | Pass |
| 80d131 | Get Transaction Timeline (Missing Token) | `GET /transactions/:id/timeline` | No authentication token is provided. | Send a GET request without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Error: `Missing token`.<br>Request ID: `fcaaf4c1-a478-46a2-b30f-9175b880d131`<br>Test Results: Passed. | Pass |
| da6a8c | Get Transaction Timeline (Invalid Token) | `GET /transactions/:id/timeline` | Invalid authentication token is provided. | Send a GET request using an invalid token. | 401 Unauthorized | 401. Actual Error: `Missing token`.<br>Request ID: `da6a8c`.<br>Test Results: 2/2 Passed. | Inconclusive |
| c20e72 | Get Transaction Timeline (Not Found) | `GET /transactions/:id/timeline` | — | Send a GET request using a non-existing Transaction ID. | 404 Not Found | 404 Not Found. Error: `Transaction not found`.<br>Request ID: `484f7101-01f2-4951-8884-ea0b04c20e72`.<br>Test Results: 2/2 Passed. | Pass |
| — | Get Transactions (Filter by Status) | `GET /transactions` | — | Send a GET request with filter field `status` and filter value `completed`. | 200 OK | 200 OK.<br>Filter Field: `status`<br>Filter Value: `completed` | Pass |
| c18c21 | Get Transaction by ID (Missing Token) | `GET /transactions/:id` | No authentication token is provided. | Send a GET request without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Error: `Missing token`.<br>Request ID: `6cf06509-d8ec-4a5e-a068-01aae7c18c21`.<br>Test Results: 2/2 Passed. | Pass |
| 8b922ca9 | Get Transaction by ID (Invalid Token) | `GET /transactions/:id` | Invalid authentication token is provided. | Send a GET request using an invalid token. | 401 Unauthorized | 401. Actual Error: `Missing token`.<br>Request ID: `8b922ca9-e487-44c9-9fcb-c89661acbef5`.<br>Test Results: 2/2 Passed. | Inconclusive |
| — | Get Transactions (Admin Account, Filter by Status) | `GET /transactions` | Admin account is used. | Send a GET request with filter field `status` and filter value `completed` using the Admin account. | 200 OK | 200 OK.<br>Filter Field: `status`<br>Filter Value: `completed`<br>Total Transactions: 2<br>Test Results: Passed. | Pass |
| 18adf8 | Get Transactions (Missing Token) | `GET /transactions` | No authentication token is provided. | Send a GET request without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Error: `Missing token`.<br>Request ID: `cbff37cf-43d8-4bec-9117-dfe3c18adf8e`.<br>Test Results: 2/2 Passed. | Pass |
| 261127 | Get Transactions (Invalid Token) | `GET /transactions` | Invalid authentication token is provided. | Send a GET request using an invalid token. | 401 Unauthorized | 401 Unauthorized. Actual Error: `Missing token`.<br>Request ID: `261127`.<br>Test Results: 2/2 Passed. | Inconclusive |
| — | Get Transactions (Agent Account, Filter by Status) | `GET /transactions` | Agent account is used. | Send a GET request with filter `status=completed` using the Agent account. | 200 OK | Response: 2 transactions.<br>Transaction 1: `cash_in` – 100000 poisha<br>Transaction 2: `float_load` – 500000 poisha<br>Filter: `status=completed`<br>Test Results: 3/3 | 3/3 |
| 18aeff | Get Transactions (Agent Account, Invalid Sort Parameter) | `GET /transactions` | Agent account is used. | Send a GET request with an invalid sort parameter using the Agent account. | 400 Bad Request | 400 Bad Request. Error: `sort_by must be asc or desc`.<br>Request ID: `96575e12-ce93-4347-8efe-b9b87418aeff`.<br>Test Results: 2/2 Passed. | Pass |
| — | Get Transactions (Agent Account, Valid Sort Parameter) | `GET /transactions` | Agent account is used. | Send a GET request with the sort parameter `asc` using the Agent account. | 200 OK | 200 OK.<br>Sort Parameter: `asc`<br>First Transaction: `float_load`<br>Second Transaction: `cash_in`<br>Test Results: Passed. | Pass |
| d141c6 | Get Transactions (Agent Account, Missing Filter Value) | `GET /transactions` | Agent account is used. | Send a GET request with a missing filter value using the Agent account. | 400 Bad Request | 400 Bad Request. Error: `filter_field and filter_value must be provided together`.<br>Request ID: `5bbb0508-f202-4a21-9ab5-665809d141c6`.<br>Test Results: 2/2 Passed. | Pass |
| — | Get Transactions (Agent Account, Valid Filter Field) | `GET /transactions` | Agent account is used. | Send a GET request with filter field `type` and filter value `cash_in`. | 200 OK | 200 OK.<br>Filter Field: `type`<br>Filter Value: `cash_in`<br>Returned Transactions: 1<br>Transaction Type: `cash_in` | Pass |
| — | Get Transactions (Merchant Account) | `GET /transactions` | Merchant account is used. | Send a GET request to `/transactions` using the Merchant account. | 200 OK | 200 OK. Test Results: 3/3 Passed. | Pass |
| — | Get Transactions (Merchant Account, Filter by Status) | `GET /transactions` | Merchant account is used. | Send a GET request with filter `status=completed` using the Merchant account. | 200 OK | 200 OK. Response: Empty Array `[]`. Test Results: 3/3 Passed. | Pass |
| 2aea4f | Get Transactions (Merchant Account, Invalid Sort Parameter) | `GET /transactions` | Merchant account is used. | Send a GET request with an invalid sort parameter using the Merchant account. | 400 Bad Request | 400 Bad Request. Error: `sort_by must be asc or desc`.<br>Request ID: `6b87ff2d-dff5-4dac-831a-2283522aea4f` | Pass |
| 3ad3c5 | Get Transactions (Merchant Account, Missing Token) | `GET /transactions` | No authentication token is provided. | Send a GET request to `/transactions` without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Error: `Missing token`.<br>Request ID: `ee41b914-f6bc-4ca5-a53d-acb1413ad3c5`.<br>Test Results: 2/2 Passed. | Pass |
| — | Get Transactions (Merchant Account, Valid Sort Parameter) | `GET /transactions` | Merchant account is used. | Send a GET request with the sort parameter `asc` using the Merchant account. | 200 OK | 200 OK. Sort Parameter: `asc`. Response: Empty Array `[]`. Test Results: 3/3 Passed. | Pass |
| — | Get Transactions (Merchant Account, Valid Filter Field) | `GET /transactions` | Merchant account is used. | Send a GET request with filter `type=cash_in` using the Merchant account. | 200 OK | 200 OK. Filter: `type=cash_in`. Response: `[]`. Test Results: 3/3 Passed. | Pass |
| c20f2f | Get Transaction by ID (Valid Customer Access) | `GET /transactions/:id` | Customer account is used. | Send a GET request to retrieve the transaction by ID using valid Customer access. | 200 OK | 200 OK.<br>Request ID: `593227e6-24ff-4ca7-a148-ce10f8c20f2f` | Pass |
| 7c8a5b | Get Transaction by ID (Valid Agent Access) | `GET /transactions/:id` | Agent account is used. | Send a GET request to retrieve the transaction by ID using valid Agent access. | 200 OK | 200 OK.<br>Request ID: `98b39916-9e55-4275-bb23-61174b7c8a5b`<br>Test Results: 3/3 Passed. | Pass |
| 519591 | Get Transaction by ID (Admin Account) | `GET /transactions/:id` | Admin account is used. | Send a GET request to retrieve the transaction by ID using the Admin account. | 200 OK | 200 OK.<br>Request ID: `a1214493-ac0b-4b11-b3a5-36a3f7519591`<br>Ledger Entries: 4<br>Test Results: 3/3 Passed. | Pass |
| — | Get Transaction Timeline (Valid Customer Access) | `GET /transactions/:id/timeline` | Customer account is used. | Send a GET request to retrieve the transaction timeline using valid Customer access. | 200 OK | 200 OK.<br>Timeline Event: `completed`<br>Actor Role: `agent`<br>Test Results: 3/3 Passed. | Pass |
| — | Get Transaction Timeline (Valid Agent Access) | `GET /transactions/:id/timeline` | Agent account is used. | Send a GET request to retrieve the transaction timeline using valid Agent access. | 200 OK | 200 OK.<br>Timeline Event: `completed`<br>Actor Role: `agent`<br>Test Results: 3/3 Passed. | Pass |
| — | Get Transaction Timeline (Admin Account) | `GET /transactions/:id/timeline` | Admin account is used. | Send a GET request to retrieve the transaction timeline using the Admin account. | 200 OK | 200 OK.<br>Timeline Event: `completed`<br>Actor Role: `agent`<br>Test Results: Passed. | Pass |
| 71f854 | Get Transaction Timeline (Missing Token) | `GET /transactions/:id/timeline` | No authentication token is provided. | Send a GET request without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Error: `Missing token`.<br>Request ID: `cccf8e2b-d806-4c54-8e9f-ccc8071f854f`<br>Test Results: 2/2 Passed. | Pass |
| a8147e | Get Transaction Timeline (Invalid Token) | `GET /transactions/:id/timeline` | Invalid authentication token is provided. | Send a GET request using an invalid token. | 401 Unauthorized | 401 Unauthorized.<br>Expected Error: `Invalid token`<br>Actual Error: `Invalid token`<br>Request ID: `5e5f5696-edaf-4a4b-936d-c2b4f0a8147e`<br>Test Results: 2/2 Passed. | Pass |
# System Testing Report

## 2. Test Cases

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 7cde4e | Customer Merchant Payment (Valid Data) | — | — | Send a Customer Merchant Payment request with valid data. | 201 Created | 201 Created. Request ID: `04885673-5678-4eb9-80c9-53036d7cde4e` | Pass |
| c41ed9 | Refund Merchant Payment (Partial Refund) | — | Original merchant payment transaction exists. | Send a refund request for a partial amount. | 201 Created | 201 Created.<br>Transaction Type: `refund`<br>Transaction Status: `completed`<br>Refund Amount: ৳250<br>Fee Returned: 250 poisha (৳2.50)<br>Parent Transaction ID: `d3737b87-70f2-41af-843f-68f1f6b22bf5`<br>Request ID: `68e6182a-be29-452c-8ba5-f960c7c41ed9` | Pass |
| b2b8bd | Verify Original Transaction After Refund | — | Original transaction and partial refund exist. | Retrieve and verify the original transaction after refund. | 200 OK | 200 OK.<br>Original Transaction: `d3737b87-70f2-41af-843f-68f1f6b22bf5`<br>Original Amount: 50000 poisha<br>Refunded Amount: 25000 poisha<br>Remaining Refundable Amount: 25000 poisha<br>Request ID: `0657c9c7-ee9a-45c5-91e9-cf47b0b2b8bd` | — |
| b835a5 | Refund Merchant Payment (Remaining Amount) | — | Original merchant payment has a remaining refundable amount. | Send a refund request for the remaining refundable amount. | — | Transaction ID: `b30e5b29-515a-4797-a691-61ca59c19408`<br>Type: `refund`<br>Status: `completed`<br>Refund Amount: 25000 poisha (৳250)<br>Fee Returned: 250 poisha (৳2.50)<br>Parent Transaction ID: `d3737b87-70f2-41af-843f-68f1f6b22bf5`<br>Request ID: `bc25f212-0edb-4f06-bd9b-353f98b835a5` | — |
| 419021 | Verify Original Transaction After Full Refund | — | Original transaction has received two refunds. | Retrieve and verify the original transaction after full refund. | 200 OK | 200 OK.<br>Original Amount: 50000 poisha (৳500)<br>First Refund: 25000 poisha<br>Second Refund: 25000 poisha<br>Total Refunded: 50000 poisha (৳500)<br>Timeline Refund Events: 2<br>Request ID: `254b3c1c-81a6-479d-a9c2-648c72419021` | — |
| 823061 | Refund Merchant Payment (Exceeding Refund Limit) | — | — | Send a refund request exceeding the refundable balance. | 400 Bad Request | 400 Bad Request. Error Message: `Refund amount exceeds the refundable balance` | Pass |
| 909681 | Customer Cash-out (Valid Data) | — | Customer is authenticated and has sufficient balance. Agent account is available. | Send a valid cash-out request. | 201 Created | 201 Created.<br>Transaction Type: `cash_out`<br>Transaction Status: `completed`<br>Amount: 10,000 poisha = ৳100<br>Customer Fee: 1,000 poisha = ৳10<br>Agent Commission: 700 poisha = ৳7<br>Customer Debit: 11,000 poisha = ৳110<br>Agent Credit: 10,700 poisha = ৳107 | Pass |
| a53502 | Cash-out (Missing Token) | — | No authentication token is provided. | Send a cash-out request without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Error Message: `Missing token`.<br>Script Tests: 2/2 Passed.<br>ID: `a53502` | Pass |
| 382663 | Cash-out (Wrong Role - Agent) | — | Agent is authenticated with a valid JWT token. | Send a cash-out request using an Agent account. | 403 Forbidden | 403 Forbidden. Error: `Only customer accounts can cash out`.<br>Script Tests: 2/2 Passed. | Pass |
| — | Cash-out (Missing Agent Phone) | — | Customer is authenticated. | Send a cash-out request without the agent phone number. | 400 Bad Request | 400 Bad Request. Error: `agentPhone, amount and pin are required`.<br>Script Tests: 2/2 Passed. | Pass |
| 6091d7 | Cash-out (Missing Amount) | — | Customer is authenticated. | Send a cash-out request without the amount field. | 400 Bad Request | 400 Bad Request. Error: `agentPhone, amount and pin are required` | Pass |
| d3462 | Cash-out (Missing PIN) | — | Customer is authenticated. | Send a cash-out request without the PIN field. | 400 Bad Request | 400 Bad Request. Error: `agentPhone, amount and pin are required`.<br>Request ID: `8d3462` | Pass |
| 3f4241 | Cash-out (Non-integer Amount) | — | Customer is authenticated. | Enter amount `10000.5` and send a cash-out request. | 400 Bad Request | 400 Bad Request. Error: `amount must be a positive integer (poisha)` | Pass |
| 755a96 | Cash-out (Agent Not Found) | — | Customer is authenticated. | Send a cash-out request using a non-existing Agent. | 404 Not Found | 404 Not Found. Error: `Agent not found` | Pass |
| f8a78c | Cash-out (Target is Not an Agent) | — | Customer is authenticated and target account exists. | Send a cash-out request with a target account that is not an Agent. | 400 Bad Request | 400 Bad Request. Error: `Cash-out target must be an agent account` | Pass |
| 77dddb | Cash-out (Invalid PIN) | — | Customer is authenticated. | Send a cash-out request with an incorrect PIN. | 401 Unauthorized | 401 Unauthorized. Error: `Incorrect PIN` | Pass |
| b48c10 | Cash-out (Below Minimum Amount) | — | Customer is authenticated. | Enter amount `999` poisha and send a cash-out request. | 400 Bad Request | 400 Bad Request. Error: `amount must be at least 1000`.<br>Script Tests: 2/2 Passed. | Pass |
| e983fb | Cash-out (Insufficient Balance) | — | Customer has insufficient wallet balance. | Send a cash-out request exceeding the available balance. | 400 Bad Request | 400 Bad Request. Error: `Insufficient balance` | Pass |
| d8a5eb | Verify Customer Wallet Balance | `GET /wallet` | Customer has completed a cash-out transaction. | Retrieve the Customer wallet and verify balance and usage information. | 200 OK | 200 OK.<br>Customer Balance: 88,500 poisha = ৳885<br>Daily Used: 10,000 poisha<br>Monthly Used: 60,000 poisha<br>Tier: BASIC<br>KYC Status: unverified | — |
| — | Verify Cash-out Transaction Details | `GET /transactions/:id` | Cash-out transaction exists. | Retrieve and verify the cash-out transaction details. | — | Transaction ID: `74cef9`<br>Type: `cash_out`<br>Status: `completed`<br>Amount: 10,000 poisha (৳100)<br>Fee: 1,000 poisha (৳10)<br>Agent Commission: 700 poisha (৳7) | — |
| 2629f5 | Verify Agent Wallet After Duplicate Cash-out | `GET /wallet` | Agent account is available after duplicate cash-out attempt. | Retrieve the Agent wallet and verify the balance. | 200 OK | 200 OK.<br>Agent Balance: 421,900 poisha | — |
| 58b9f2 | Create Payment Request | `POST /payment-requests` | Requester and payer accounts are available. | Create a payment request from Mina Rahman to Bob Rahman. | — | Requester: Mina Rahman<br>Payer: Bob Rahman<br>Amount: 5,000 poisha (৳50)<br>Status: `pending`<br>Note: null<br>Transaction ID: null | — |
| be82f7 | Verify Payment Request Details | `GET /payment-requests/:id` | Payment request exists. | Retrieve and verify the payment request details. | — | Requester: Mina<br>Payer: Bob<br>Amount: 5,000 poisha (৳50)<br>Status: `pending`<br>Transaction ID: null | — |
| d410c7 | Get Payment Requests List | `GET /payment-requests` | Payment request exists. | Send a GET request to retrieve the payment requests list. | 200 OK | Payment Request ID: `a6c399`<br>Amount: 5,000 poisha (৳50)<br>Status: 200 OK<br>Requester: Mina<br>Payer: Bob | — |
| d410c7 | Get Payment Requests Without Token | `GET /payment-requests` | No authentication token is provided. | Send a GET request without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Actual Result: `Missing token` | Pass |
| 90c906 | Get Payment Request Details Without Token | `GET /payment-requests/:id` | No authentication token is provided. | Send a GET request without an Authorization token. | 401 Unauthorized | 401 Unauthorized. Actual Result: `Missing token` | Pass |
| fd7ea4 | Non-Existing Payment Request | `GET /payment-requests/:id` | Payment request does not exist. | Send a GET request using a non-existing Payment Request ID. | — | Error: `Payment request not found` | — |
| 3d4e56 | Verify Payment Request Details | `GET /payment-requests/:id` | Payment request exists. | Retrieve and verify the payment request details. | 200 OK | 200 OK. Actual Result: Payment request details returned successfully. | Pass |
| efe1d8 | Get Payment Requests with Invalid Sort | `GET /payment-requests` | — | Send a GET request with an invalid sort parameter. | 400 Bad Request | 400 Bad Request. Actual Result: `sort_by must be asc or desc` | Pass |
| — | Get Payment Requests Filtered by Invalid Status | `GET /payment-requests` | Customer is authenticated. | Send GET request with `filter_field=status` and `filter_value=invalid`. | Not specified in API documentation. | 200 OK. Actual Result: Empty array returned. | Observation (requires specification review) |
| a6c399 | Get Payment Requests Filtered by Amount | `GET /payment-requests` | Customer is authenticated. | Send GET request with `filter_field=amount` and `filter_value=5000`. | 200 OK | 200 OK. Actual Result: Payment request with amount 5000 was returned. Its current status was expired. | Pass |
| a6c399 | Get Payment Requests Filtered by Requester ID | `GET /payment-requests` | Customer Mina is authenticated. | Send GET request with `filter_field=requesterId` and Mina's requester ID. | 200 OK | 200 OK. Actual Result: Payment request belonging to the specified requester was returned. | Pass |
| a6c399 | Get Payment Requests Filtered by Payer ID | `GET /payment-requests` | Customer Mina is authenticated. | Send GET request with `filter_field=payerId` and Bob's payer ID. | 200 OK | 200 OK. Actual Result: Payment request associated with the specified payer was returned. | Pass |
| e5fb6c | Create New Payment Request | `POST /payment-requests` | Mina is authenticated as a customer; Bob is a registered customer. | Send POST request to `/payment-requests` with `payerPhone`, `amount`, `expiresInMinutes`, and `note`. | 201 Created | 201 Created. Actual Result: Payment request created successfully with pending status. | Pass |
| 21fba2 | Verify New Payment Request Details | `GET /payment-requests/9533f186-0a6e-423e-bbac-922ec69ca07f` | Mina is authenticated and the payment request exists. | Send GET request to `/payment-requests/9533f186-0a6e-423e-bbac-922ec69ca07f`. | 200 OK | 200 OK. Actual Result: Payment request details returned successfully with pending status and amount 5000. | Pass |
| 5a3c42 | Create Payment Request (Missing Amount) | `POST /payment-requests` | — | Send a POST request without the amount field. | 400 Bad Request | Actual Response: `payerPhone and amount are required`.<br>Request ID: `f4e9caad-d0f4-4b22-ac25-993dd5a3c42a` | — |
| 588af2 | Create Payment Request Below Minimum Amount | `POST /payment-requests` | — | Enter `amount = 999` poisha and send the request. | 400 Bad Request | 400 Bad Request. Response: `amount must be at least 1000`.<br>Request ID: `46d1c612-3070-475c-9519-cac66d588af2` | Pass |
| 3aa50a | Payment Request (Invalid Expiry Time) | `POST /payment-requests` | — | Set `expiresInMinutes = 4` and send the request. | 400 Bad Request | 400 Bad Request. Response: `expiresInMinutes must be an integer between 5 and 1440` | Pass |
| bac536 | Payment Request (Long Note Validation) | `POST /payment-requests` | — | Provide a note with a length over 100 characters. | 400 Bad Request | 400 Bad Request. Response: `note must be at most 100 characters` | Pass |
| 9050ea | Payment Request with Excessive Expiry | `POST /payment-requests` | — | Set `expiresInMinutes = 1441` and send the request. | 400 Bad Request | 400 Bad Request. Response: `expiresInMinutes must be an integer between 5 and 1440` | Pass |
| 56fb11 | Send Money - Valid Transaction | — | Sender Mina and recipient Bob are available. | Send a valid money transfer request from Mina to Bob. | 201 Created | 201 Created.<br>Sender: Mina<br>Recipient: Bob<br>Amount: 1000 poisha<br>Actual Fee: 500 poisha | — |
| 01e354 | Send Money (Missing Recipient Phone) | — | — | Send a money transfer request without `recipientPhone`. | 400 Bad Request | 400 Bad Request. Response: `recipientPhone, amount and pin are required` | Pass |
| a81041 | Send Money Below Minimum Amount | — | — | Set `amount = 999` poisha and send the money transfer request. | 400 Bad Request | 400 Bad Request. Response: `amount must be at least 1000` | Pass |
| 73a116 | Send Money to Own Account | — | — | Enter the sender's own phone number as the recipient phone number. | 400 Bad Request | 400 Bad Request. Response: `Cannot send money to yourself` | Pass |
# System Testing Report

## 2. Test Cases

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| de91aa | Send Money to Agent Account | — | Agent account is available. | Send money to an Agent account. | 400 Bad Request | 400 Bad Request. Response: `Recipient must be a customer account`.<br>Request ID: `f43a0cfa-bc7f-4f45-856d-7a6395de91aa` | Pass |
| 182b44 | Send Money with Long Reference | — | — | Enter a reference over 100 characters and send the request. | 400 Bad Request | 400 Bad Request. Response: `reference must be at most 100 characters` | Pass |
| — | Send Money with Invalid Authentication Token | — | Invalid authentication token is provided. | Send a money transfer request using an invalid authentication token. | 401 Unauthorized | 401 Unauthorized | Pass |
| 2d6a38 | Verify Send Money Transaction Details | — | A send money transaction has been completed. | Retrieve and verify the send money transaction details. | — | Type: `send`<br>Status: `completed`<br>Amount: 1000 poisha (৳10)<br>Fee: 500 poisha (৳5)<br>Total Debit: 1500 poisha (৳15) | — |
| 3d14ff | Send Money Exceeding Transaction Limit | — | Customer has reached or exceeded the transaction limit. | Send money exceeding the per-transaction limit. | 400 Bad Request | 400 Bad Request. Response: `Per-transaction limit exceeded` | — |
| 8c5a81 | Submit KYC Application | `POST /kyc` | Customer is authenticated. | Submit a KYC application. | — | 201 Created.<br>KYC Status: 200 OK | — |
| 3e4e2d | Verify KYC Submission Status | — | KYC application has been submitted. | Retrieve and verify the KYC submission status. | 200 OK | 200 OK.<br>KYC Status: `submitted` | — |
| b35755 | Submit KYC Without Authentication | `POST /kyc` | No authentication token is provided. | Send a KYC submission request without an authentication token. | 401 Unauthorized | 401 Unauthorized. Response: `Missing token` | — |
| b85e98 | Submit KYC with Invalid NID | `POST /kyc` | Customer is authenticated. | Submit KYC with an invalid NID number. | 400 Bad Request | 400 Bad Request. Response: `nidNumber must be 10, 13 or 17 digits` | — |
| d7d680 | Submit KYC with Invalid Date of Birth | `POST /kyc` | Customer is authenticated. | Submit KYC with an invalid date of birth. | 400 Bad Request | 400 Bad Request. Response: `dateOfBirth must be a valid date in YYYY-MM-DD format` | — |
| e0951f | Admin Get All KYC Submissions | — | Admin is authenticated and KYC submissions exist. | Retrieve all KYC submissions using the Admin account. | 200 OK | 200 OK.<br>KYC Status: `submitted`<br>KYC Submission ID: `e0951f` | Pass |
| e5b58b | Admin Approve KYC | — | Admin is authenticated and a submitted KYC application exists. | Approve the customer's KYC application. | 200 OK | 200 OK.<br>KYC Status: `verified`<br>Reviewed At: `2026-12-14T14:52:25.432Z` | — |
| 0e0854 | Verify Customer KYC After Approval | — | Customer KYC has been approved by Admin. | Retrieve and verify the customer's KYC status after approval. | 200 OK | 200 OK.<br>KYC Status: `verified`<br>Account Tier: `FULL` | — |
| c098d6 | Create Dispute for Fully Refunded Payment | `POST /disputes` | Transaction has already been fully refunded. | Submit a dispute for a fully refunded payment. | 409 Conflict | 409 Conflict. Response: `Transaction has already been fully refunded` | — |
| 44972e | Admin Reject Bob KYC | — | Admin is authenticated and Bob's KYC application exists. | Reject Bob Rahman's KYC application. | 200 OK | 200 OK.<br>Customer: Bob Rahman<br>KYC Status: `rejected`<br>Rejection Reason: `NID photo unreadable` | — |
| c46100 | Verify Bob Rejected KYC | — | Bob Rahman's KYC application has been rejected. | Retrieve and verify Bob's KYC status. | 200 OK | 200 OK.<br>Customer: Bob Rahman<br>KYC Status: `rejected`<br>Tier: `BASIC` | — |
| 4d2128 | Merchant Payment Successful | — | Customer and Merchant accounts are available. | Submit a valid merchant payment request. | — | 201 Created.<br>Transaction Type: `merchant_payment`<br>Transaction ID: `4d844430-7158-43f1-88ab-2d6286bffc3e`<br>Amount: 5,000 poisha (৳50)<br>Merchant Fee: 50 poisha<br>Refunded Amount: 0 | — |
| f36205 | Create Dispute for Merchant Payment | `POST /disputes` | Merchant payment transaction exists. | Create a dispute for the merchant payment transaction. | — | Transaction ID: `4d844430-7158-43f1-88ab-2d6286bffc3e`<br>Reason: `not_received`<br>Status: `opened`<br>Refunded Amount: 0 | — |
| — | Verify Created Dispute Details | `GET /disputes/:id` | Dispute has been created. | Retrieve the dispute details. | — | Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`<br>Transaction ID: `4d844430-7158-43f1-88ab-2d6286bffc3e`<br>Reason: `not_received`<br>Status: `opened`<br>Refunded Amount: 0 | — |
| 127a3e | Admin Review Dispute | — | Admin is authenticated and dispute exists. | Admin reviews the created dispute. | — | Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`<br>Previous Status: `opened`<br>Current Status: `under_review`<br>Refunded Amount: 0<br>Request ID: `127a3e` | — |
| c7835af9 | Admin Resolve Dispute with Partial Refund | — | Dispute is under review. | Admin resolves the dispute by approving a partial refund. | — | Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`<br>Status: `refunded`<br>Refunded Amount: 2000 poisha (৳20)<br>Resolution Note: `Partial refund approved`<br>Refund Transaction ID: `3d1495f9-ce13-4fee-bd02-f8bba4493fda`<br>Request ID: `c7835af9-565a-48b3-8a13-03dee1514d07` | — |
| 168336 | Verify Dispute After Partial Refund | `GET /disputes/:id` | Dispute has been resolved with a partial refund. | Retrieve and verify the dispute status and refund details. | — | Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`<br>Status: `refunded`<br>Refunded Amount: 2000 poisha (৳20)<br>Resolution Note: `Partial refund approved`<br>Request ID: `931fa823-33ab-461c-9d56-1c60816e8336` | — |
| ecf9c2 | Verify Refund Transaction Details | `GET /transactions/:id` | Refund transaction has been created. | Retrieve and verify the refund transaction details. | — | Transaction ID: `3d1495f9-ce13-4fee-bd02-f8bba4493fda`<br>Type: `refund`<br>Status: `completed`<br>From: Merchant Sabbir<br>To: Customer Mina<br>Refund Amount: 2000 poisha (৳20)<br>Fee: 0<br>Parent Transaction ID: `4d844430-7158-43f1-88ab-2d6286bffc3e`<br>Request ID: `ecf9c2` | — |
| 1fcdcf | Verify Wallet Balance After Partial Refund | `GET /wallet` | Customer token is available and partial refund has been completed. | 1. Set the Customer token.<br>2. Send a GET `/wallet` request. | — | API returned 200 OK. | Pass |
| 64b2b6 | Access Dispute Using Another Customer Account | `GET /disputes/:id` | User Bob is authenticated. Dispute belongs to Mina. | Send a GET request to `/disputes/:id` using Bob's account. | 403 Forbidden | 403 Forbidden | Pass |
| c802a1 | Submit KYC Using Merchant Account | `POST /kyc` | Merchant is authenticated. | Send a POST request to `/kyc` using the Merchant account. | 403 Forbidden | 403 Forbidden. Response: `Only customer accounts can submit KYC` | Pass |
| 189db3 | Submit KYC with Missing Date of Birth | `POST /kyc` | Customer is authenticated. | Submit KYC without the `dateOfBirth` field. | 400 Bad Request | 400 Bad Request. Response: `fullName, nidNumber and dateOfBirth are required` | Pass |
| 4866ca | KYC Under-18 Validation | `POST /kyc` | Customer is authenticated. | Submit KYC with Date of Birth `2015-05-20`. | 400 Bad Request | 400 Bad Request. Response: `You must be at least 18 years old` | Pass |
| 34b677 | Duplicate NID Validation | `POST /kyc` | Another customer has already registered using the same NID. | Submit KYC using an already registered NID number. | 409 Conflict | 409 Conflict | Pass |
| 54f9ec | Submit KYC After Verification | `POST /kyc` | Customer's KYC is already verified. | Send another KYC submission request. | 409 Conflict | 409 Conflict. Response: `KYC is already verified` | Pass |
| 34509f | KYC Age Validation | `POST /kyc` | Customer is authenticated and is under 18 years old. | Submit KYC using a date of birth that does not meet the minimum age requirement. | 400 Bad Request | 400 Bad Request. Response: `You must be at least 18 years old` | Pass |
| 5723cd | Change PIN With Invalid New PIN | `POST /me/pin` | Customer is authenticated. | Submit a PIN change request with an invalid new PIN length. | 400 Bad Request | 400 Bad Request. Response: `PIN must be exactly 5 digits` | Pass |
| 1f5f20 | Change PIN With Missing Fields | `POST /me/pin` | Customer is authenticated. | Submit a PIN change request without the required fields. | 400 Bad Request | 400 Bad Request | Pass |
| 00705a | Change PIN Same as Current PIN | `POST /me/pin` | Customer is authenticated and current PIN is available. | Submit a PIN change request using the same current and new PIN. | 400 Bad Request | 400 Bad Request. Response: `New PIN must be different from the current PIN` | Pass |

# System Testing Report

## 3. Defect Reports

### DEF-01: Registration with Password Below Minimum Length

| Field | Details |
|---|---|
| **ID** | 7fc035 |
| **Title** | Registration with Password Below Minimum Length |
| **Severity** | — |
| **Test Case No.** | 10 |
| **Flag** | — |

**Steps to Reproduce:**

1. Configure a valid Base URL and API key in Postman.
2. Send a POST request to `/auth/register` with a 5-character password.

**Expected:** The API should reject the registration request because the password contains fewer than 6 characters.

**Actual:** The API successfully created a customer account with a 5-character password.

**Verdict:** Fail

---

### DEF-02: Register Customer with Invalid Phone Number

| Field | Details |
|---|---|
| **ID** | 5ea447 |
| **Title** | Register Customer with Invalid Phone Number |
| **Severity** | — |
| **Test Case No.** | 11 |
| **Flag** | — |

**Steps to Reproduce:**

1. Open the `10 - Register Customer (Invalid Phone)` request.
2. Select `POST /auth/register`.
3. Provide valid name, unique email, password, and PIN.
4. Enter an invalid phone number: `02123456789`.
5. Set the role to `customer`.
6. Send the request.

**Expected:** The API should reject the registration request because the phone number does not follow the documented Bangladeshi mobile number format.

**Actual:** The API accepted the invalid phone number and returned `201 Created`, indicating successful customer registration.

**Verdict:** Fail

---

### DEF-03: Unauthorized Merchant Can View Another User's Transaction

| Field | Details |
|---|---|
| **ID** | bb796 |
| **Title** | Unauthorized Merchant Can View Another User's Transaction |
| **Severity** | — |
| **Test Case No.** | 44 |
| **Flag** | — |

**Affected Endpoint:** `GET /transactions/:id`

**Steps to Reproduce:**

1. Login using a Merchant account.
2. Save the merchant token.
3. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a`.
4. Check the response status and transaction details.

**Expected:** The API should return `403 Forbidden` because the merchant is neither the sender nor the receiver of the transaction.

**Actual:** The API returned `200 OK` and exposed the transaction details, including transaction type, amount, sender ID, receiver ID, and timeline.

**Verdict:** FAIL

---

### DEF-04: Unauthorized Timeline Access

| Field | Details |
|---|---|
| **ID** | — |
| **Title** | Unauthorized Timeline Access |
| **Severity** | — |
| **Test Case No.** | 45 |
| **Flag** | — |

**Affected Endpoint:** `GET /transactions/:id/timeline`

**Expected:** The API should return `403 Forbidden` when an unauthorized user requests another user's transaction timeline.

**Actual:** The API returned `200 OK` and exposed the transaction timeline, including event, actor ID, actor role, and timestamp.

**Verdict:** FAIL

---

### DEF-05: Internal Server Error When Customer Requests Transaction Timeline

| Field | Details |
|---|---|
| **ID** | 73b1fe |
| **Title** | Internal Server Error When Customer Requests Transaction Timeline |
| **Severity** | — |
| **Test Case No.** | — |
| **Flag** | — |

**Affected Endpoint:** `GET /transactions/:id/timeline`

**Steps to Reproduce:**

1. Login using the Customer account that received the transaction.
2. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a/timeline`.
3. Check the response.

**Expected:** The API should return `200 OK` with the transaction timeline.

**Actual:** The API returned `500 Internal Server Error`.

**Verdict:** FAIL

---

### DEF-06: Internal Server Error for Invalid Wallet Statement Filter Field

| Field | Details |
|---|---|
| **ID** | 23bfdf |
| **Title** | Internal Server Error for Invalid Wallet Statement Filter Field |
| **Severity** | Medium |
| **Test Case No.** | 50 |
| **Flag** | — |

**Affected Endpoint:** `GET /wallet/statement`

**Steps to Reproduce:**

1. Login using a valid Customer account.
2. Send a GET request to `/wallet/statement`.
3. Set `filter_field=invalidField`.
4. Set `filter_value=test`.
5. Check the response.

**Expected:** The API should return `400 Bad Request` for an invalid filter field.

**Actual:** The API returned `500 Internal Server Error`.

**Verdict:** FAIL

---

### DEF-07: Get Transactions with Invalid Filter Field

| Field | Details |
|---|---|
| **ID** | 856540 |
| **Title** | Get Transactions (Invalid Filter Field) |
| **Severity** | — |
| **Test Case No.** | 72 |
| **Flag** | — |

**Expected Status:** 400

**Actual Status:** 500

**Expected:** Invalid filter field error.

**Actual:** Internal server error.

**Request ID:** `e09f42e0-2fd0-4e3b-b51b-d52ee5856540`

**Test Results:** 1/2 Passed

**Verdict:** FAIL

---

### DEF-08: Get Transaction by ID (Merchant Account)

| Field | Details |
|---|---|
| **ID** | d6f292 |
| **Title** | Get Transaction by ID (Merchant Account) |
| **Severity** | — |
| **Test Case No.** | 76 |
| **Flag** | — |

**Expected Status:** 403

**Actual Status:** 200 OK

**Expected:** Permission denied.

**Actual:** Transaction details returned.

**Additional Details:**
- Ledger Entries: Empty array
- Timeline: 1 event
- Request ID: `156b60e8-534c-4b21-8acf-569589d6f292`

**Test Results:** 0/2

---

### DEF-09: Get Transaction Timeline (Merchant Account)

| Field | Details |
|---|---|
| **ID** | — |
| **Title** | Get Transaction Timeline (Merchant Account) |
| **Severity** | — |
| **Test Case No.** | 79 |
| **Flag** | — |

**Expected Status:** 403

**Actual Status:** 200 OK

**Actual Response:** Timeline returned.

**Test Results:** 0/2

**Verdict:** FAIL

---

### DEF-10: Get Transactions (Admin Account, Invalid Filter Field)

| Field | Details |
|---|---|
| **ID** | c73298 |
| **Title** | Get Transactions (Admin Account, Invalid Filter Field) |
| **Severity** | — |
| **Test Case No.** | 88 |
| **Flag** | — |

**Expected Status:** 400

**Actual Status:** 500

**Actual Error:** Internal server error.

**Request ID:** `1e3721ad-ca43-469d-96c6-436d52c73298`

**Test Results:** 1/2 Passed

**Verdict:** FAIL

---

### DEF-11: Get Transactions (Agent Account, Invalid Filter Field)

| Field | Details |
|---|---|
| **ID** | cebaa2 |
| **Title** | Get Transactions (Agent Account, Invalid Filter Field) |
| **Severity** | — |
| **Test Case No.** | 93 |
| **Flag** | — |

**Expected Status:** 400

**Actual Status:** 500

**Actual Error:** Internal server error.

**Request ID:** `09093b32-a9f0-4586-ab75-fd9b4fcebaa2`

**Test Results:** 1/2 Passed

**Verdict:** FAIL

---

### DEF-12: Get Transactions (Merchant Account, Invalid Filter Field)

| Field | Details |
|---|---|
| **ID** | 752494 |
| **Title** | Get Transactions (Merchant Account, Invalid Filter Field) |
| **Severity** | — |
| **Test Case No.** | 100 |
| **Flag** | — |

**Expected Status:** 400

**Actual Status:** 500

**Actual Error:** Internal server error.

**Request ID:** `b89d9e02-0d35-4698-9132-b2d08c752494`

**Test Results:** 1/2 Passed

**Verdict:** FAIL

---

### DEF-13: Get Transaction by ID (Unauthorized Merchant Access)

| Field | Details |
|---|---|
| **ID** | 268dc8 |
| **Title** | Get Transaction by ID (Unauthorized Merchant Access) |
| **Severity** | — |
| **Test Case No.** | 105 |
| **Flag** | — |

**Expected Status:** 403

**Actual Status:** 200 OK

**Expected Result:** Access denied.

**Actual Result:** Transaction details returned.

**Request ID:** `9c738e87-6a8e-4de8-9323-151106268dc8`

**Test Results:** 0/2 Passed

**Verdict:** FAIL

---

### DEF-14: Get Transaction Timeline (Unauthorized Merchant Access)

| Field | Details |
|---|---|
| **ID** | — |
| **Title** | Get Transaction Timeline (Unauthorized Merchant Access) |
| **Severity** | — |
| **Test Case No.** | 109 |
| **Flag** | — |

**Expected Status:** 403

**Actual Status:** 200 OK

**Actual Result:** Transaction Timeline returned.

**Test Results:** 0/2 Passed

**Verdict:** FAIL

---

### DEF-15: Cash-out API Returns 500 for Zero Amount

| Field | Details |
|---|---|
| **ID** | 3b3ccf |
| **Title** | Cash-out API returns 500 for zero amount |
| **Severity** | Medium |
| **Test Case No.** | 3b3ccf |
| **Flag** | — |

**Expected:** 400 Bad Request

**Actual:** 500 Internal Server Error

---

### DEF-16: Cash-out (Negative Amount)

| Field | Details |
|---|---|
| **ID** | — |
| **Title** | Cash-out (Negative Amount) |
| **Severity** | — |
| **Test Case No.** | 722a3da |
| **Flag** | — |

**Steps to Reproduce:** —

**Expected:** —

**Actual:** —

---

### DEF-17: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key

| Field | Details |
|---|---|
| **ID** | dd87c5 |
| **Title** | Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key |
| **Severity** | — |
| **Test Case No.** | dd87c5 |
| **Flag** | — |

**Steps to Reproduce:**

1. Login as a customer.
2. Send a valid Cash-out request using Idempotency-Key `cashout-customer-002`.
3. Note the original transaction ID.
4. Send the same request again using the same Idempotency-Key.
5. Observe the response and ledger entries.

**Expected:** The API should return the original transaction response without creating another transaction or deducting additional money.

**Actual:** The API created a new Cash-out transaction with a different transaction ID and deducted the amount and fee again.

**Request ID:** `6a788d45-b3c6-48f9-b4ca-28b774dd87c5`

**Verdict:** FAIL

---

### DEF-18: Duplicate Cash-out Transaction Created

| Field | Details |
|---|---|
| **ID** | DEF-06 |
| **Title** | Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key |
| **Severity** | High |
| **Test Case No.** | dd87c5 |
| **Flag** | — |

**Steps to Reproduce:**

1. Login as a customer.
2. Send a valid Cash-out request with Idempotency-Key `cashout-customer-002`.
3. Note the original transaction ID.
4. Send the same request again using the same Idempotency-Key.
5. Compare the response and wallet ledger entries.

**Expected:** The API should return the original transaction response. No additional transaction or wallet deduction should occur.

**Actual:**

The API created a new transaction with ID `94906c18-d0d1-4ee2-8287-a2f70d2c14d2` instead of returning the original transaction ID `bf2131c1-7493-4794-9c0b-d57f10174de5`.

An additional 10,000 poisha cash-out amount and 1,000 poisha fee were deducted from the customer wallet.

**Verdict:** FAIL

---

### DEF-19: Get Payment Requests with Invalid Filter Field

| Field | Details |
|---|---|
| **ID** | a33423 |
| **Title** | Get Payment Requests with Invalid Filter Field |
| **Severity** | — |
| **Test Case No.** | a33423 |
| **Flag** | — |

**Expected Status:** 400

**Actual Status:** 500

**Actual Result:** Internal server error.

**Verdict:** FAIL

---

### DEF-20: Create Payment Request with Invalid Amount

| Field | Details |
|---|---|
| **ID** | 9d1f9e |
| **Title** | Create Payment Request with Invalid Amount |
| **Severity** | — |
| **Test Case No.** | 9d1f9e |
| **Flag** | — |

**Input:** `amount = 0`

**Expected:** 400 Bad Request

**Actual:** 500 Internal Server Error

**Verdict:** FAIL

---

### DEF-21: Create Payment Request with Negative Amount

| Field | Details |
|---|---|
| **ID** | 3b2c5a |
| **Title** | Create Payment Request with Negative Amount |
| **Severity** | — |
| **Test Case No.** | 3b2c5a |
| **Flag** | — |

**Input:** `amount = -1000`

**Expected:** 400 Bad Request

**Actual:** 500 Internal Server Error

**Verdict:** FAIL

---

### DEF-22: Send Money with Zero Amount

| Field | Details |
|---|---|
| **ID** | 282e68 |
| **Title** | Send Money with Zero Amount |
| **Severity** | — |
| **Test Case No.** | 282e68 |
| **Flag** | — |

**Input:** `amount = 0`

**Expected:** 400 Bad Request

**Actual:** 500 Internal Server Error

**Verdict:** FAIL

---

### DEF-23: Send Money with Negative Amount

| Field | Details |
|---|---|
| **ID** | 875c6b |
| **Title** | Send Money with Negative Amount |
| **Severity** | — |
| **Test Case No.** | 875c6b |
| **Flag** | — |

**Input:** `amount = -1000`

**Expected:** 400 Bad Request

**Actual:** 500 Internal Server Error

**Verdict:** FAIL

---

### DEF-SM: Send Money Idempotency Failure

| Field | Details |
|---|---|
| **ID** | DEF-SM |
| **Title** | Send Money Idempotency Failure |
| **Severity** | High |
| **Test Case No.** | caf97e |
| **Flag** | — |

**Expected:** Repeated requests with the same Idempotency-Key should return the original transaction without creating a duplicate.

**Actual:** A new transaction was created with a different transaction ID, causing duplicate money movement.

---

### DEF-WAL-01: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund

| Field | Details |
|---|---|
| **ID** | DEF-WAL-01 |
| **Title** | Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund |
| **Severity** | High (proposed) |
| **Test Case No.** | Request 26 and Request 27 |
| **Flag** | — |

**Module:** Wallet / Wallet Statement

**Expected:** Wallet balance and latest ledger balance are same.

**Actual:** Wallet balance 71450, but ledger balance 69450.

**Difference:** 2000 poisha.

**Evidence:**

- Wallet API Balance: 71450 poisha
- Statement Ledger Balance: 69450 poisha
- Wallet requestId: `a08ffe24-cd82-4d4a-89d3-3962e91fcdcf`
- Refund transaction ID: `3d1495f9-ce13-4fee-bd02-f8bba4493fda`
- Refund ledger entry ID: `a2ea58a7-888a-4c17-a9ca-07275f1b9cb2`

**Recheck Result:** Issue reproduced.

**Additional Evidence:**

- First wallet request: `a08ffe24-cd82-4d4a-89d3-3962e91fcdcf`
- Recheck wallet request: `a90de4c0-b290-482a-81ba-74b46f9e9995`
- Refund transaction: `3d1495f9-ce13-4fee-bd02-f8bba4493fda`
- Ledger entry: `a2ea58a7-888a-4c17-a9ca-07275f1b9cb2`

---

### DEF-01: Dispute Can Be Rejected After It Has Already Been Refunded

| Field | Details |
|---|---|
| **ID** | DEF-01 |
| **Title** | Dispute Can Be Rejected After It Has Already Been Refunded |
| **Severity** | High (Proposed) |
| **Test Case No.** | 833bc5 |
| **Flag** | — |

**Module:** Disputes

**Endpoint:** `POST /admin/disputes/:id/resolve`

**Precondition:**

- A customer dispute was successfully created.
- Admin moved the dispute from `opened` to `under_review`.
- Admin successfully resolved the dispute with a partial refund.

**Steps to Reproduce:**

1. Create a dispute for a completed merchant payment.
2. Admin reviews the dispute.
3. Admin resolves it using `decision: "refund"` with amount `2000`.
4. Verify that the dispute status becomes `refunded`.
5. Send another resolve request for the same dispute using `decision: "reject"`.

**Expected:** The API should reject the second resolution attempt with `409 Conflict`, because the dispute has already reached a final state (`refunded`).

**Actual:** The API returned `200 OK` and changed the dispute status from `refunded` to `rejected`.

The refunded amount remained `2000` poisha.

**Evidence:**

- Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`
- Refund Transaction ID: `3d1495f9-ce13-4fee-bd02-f8bba4493fda`
- Reject Request ID: `5726848a-745e-4652-b190-d18a73833bc5`
- Test Case ID: `833bc5`

**Verdict:** FAIL

**Impact:** A dispute that has already been financially resolved can be assigned a conflicting final status. This may create inconsistency between dispute records and refund records.

---

### OBS-02: Intermittent 500 Internal Server Error When Retrieving a Rejected Dispute

| Field | Details |
|---|---|
| **ID** | OBS-02 |
| **Title** | Intermittent 500 Internal Server Error When Retrieving a Rejected Dispute |
| **Severity** | Not Assigned — Requires Further Investigation |
| **Test Case No.** | bdce2e |
| **Flag** | — |

**Module:** Disputes

**Endpoint:** `GET /disputes/:id`

**Precondition:**

- A dispute was created and successfully refunded.
- The same dispute was subsequently changed to `rejected` by another admin resolution request.

**Steps to Reproduce:**

1. Open the dispute details using the customer's token.
2. Observe the API response.
3. Retry the same GET request with the same URL and authorization.

**Expected:** The API should return `200 OK` with the current dispute details and status.

**Actual:**

- First attempt returned `500 Internal Server Error`.
- Error message: `Internal server error`.
- Retry returned `200 OK`.
- The returned dispute status was `rejected`.

**Evidence:**

- Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`
- First Request ID: `bc549996-0a5d-4aac-b371-741339bdce2e`
- Test Case ID: `bdce2e`
- Retry Result: `200 OK`

**Verdict:** Inconclusive — Intermittent error observed.

**Impact:** The API temporarily failed to retrieve an existing dispute. Further repeated testing and server-side log investigation are needed before classifying this as a confirmed defect.

**Note:** Keep this observation separate from DEF-01. The retry succeeded, so a persistent GET failure has not been established.

