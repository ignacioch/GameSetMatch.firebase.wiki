Most of the requests should be commented in [main.py](https://github.com/ignacioch/GameSetMatch.firebase/blob/main/functions/main.py)

* [Register Player](#register-player)

## Register Player

```Python
def registerPlayer(req: https_fn.Request) -> https_fn.Response:
    """
    Registers a new player and adds their information to the Firestore database.
    
    This function parses JSON data from the incoming HTTP POST request and creates
    a new player entry in Firestore. The JSON payload must include the following fields:
    - name (str): The name of the player.
    - email (str): The email of the player.
    - DOB (str): The date of birth of the player, in "YYYY-MM-DD" format.
    - level (str): The skill level of the player.
    - areas (list of str, optional): An array of strings, each representing an area ID where the player is interested in participating.

    Args:
        req (https_fn.Request): The request object containing JSON data with the player's information.

    Returns:
        https_fn.Response: A JSON response containing the newly created player's data,
        including their unique Firestore ID, or an error message with an appropriate
        HTTP status code on failure. The response includes the player's name, email,
        date of birth (DOB), level, and areas of interest.
    """
```

Example request :

```bash
curl -X POST [API_ENDPOINT]/registerPlayer \
-H "Content-Type: application/json" \
-d '{
      "name": "John Doe",
      "email": "john@example.com",
      "DOB": "1990-01-01",
      "level": "beginner",
      "areas": ["North City", "South City"]
    }'
```
```