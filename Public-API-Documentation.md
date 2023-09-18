# Welcome
This page describes CTFOJ-Instancer's API. Normally, [CTFOJ](https://github.com/jdabtieu/CTFOJ) will be making these API calls, but you may still find this page useful for troubleshooting and/or development..

# Requests
All requests must be Bearer authenticated with a token generated on setup. Specifically, requests must have the header `Authorization: Bearer <TOKEN_HERE>`. All data associated with a request must be passed as JSON in the request body (and the `Content-Type: application/json` header should be set).


# Responses
If the responses succeeds, the API endpoint will respond with a JSON string like the following:
```json
{"status": "success", "data": the requested data}
```

If it fails, the API endpoint will respond with a JSON string like the following:
```json
{"status": "fail", "message": "brief reason why it failed"}
```

# API Endpoints
## `POST` /api/v1/create
### Usage
This endpoint is used to create a new challenge instance.

#### Parameters
- name: Challenge ID
- player: User ID of player that requested instance
- ~~duration: Currently unused~~
- flag: The flag

### Sample Request
```
curl -H "Authorization: Bearer API_TOKEN" \
     -H "Content-Type: application/json" \
     -X POST \
     --data '{"name": "typop", "player": 1, "duration": 600, "flag": "ctf{flag}"}' \
     http://localhost:5000/api/v1/create
```
<details>
<summary>Sample Response</summary>

```json
{
    "status": "success",
    "data": {
        "active": true,
        "conn": "nc localhost 323820",
        "expiry": 1695004211
    }
}
```
</details>


## `POST` /api/v1/query
### Usage
This endpoint is used to query the status of a challenge instance.

#### Parameters
- name: Challenge ID
- player: User ID of player that requested instance

### Sample Request
```
curl -H "Authorization: Bearer API_TOKEN" \
     -H "Content-Type: application/json" \
     -X POST \
     --data '{"name": "typop", "player": 1}' \
     http://localhost:5000/api/v1/query
```
<details>
<summary>Sample Response</summary>

```json
{
    "status": "success",
    "data": {
        "active": true,
        "conn": "nc localhost 323820",
        "expiry": 1695004211
    }
}
```
</details>

## `POST` /api/v1/destroy
### Usage
This endpoint is used to destroy a challenge instance.

#### Parameters
- name: Challenge ID
- player: User ID of player that requested instance

### Sample Request
```
curl -H "Authorization: Bearer API_TOKEN" \
     -H "Content-Type: application/json" \
     -X POST \
     --data '{"name": "typop", "player": 1}' \
     http://localhost:5000/api/v1/destroy
```
<details>
<summary>Sample Response</summary>

```json
{
    "status": "success",
    "data": true
}
```
</details>