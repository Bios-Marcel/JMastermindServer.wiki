The `lobby` path is the one in charge for creating lobbies, closing, joining and leaving them.

# Endpoints
>## create
>Creates a lobby, adds the player who created the lobby to the players and defines him as the lobbies owner.
>#### Parameters
>**guessAttempts**: *Int* - Determines the number of maximum guess attempts the codebreakers can take
>
>**Default value:** `6`
>
>**lobbySize**: *Int* - Maximum number of players
>
>**Default value:** `2`
>
>**inviteOnly**: *Boolean* - if `true`, the lobby is only joinable by its UUID
>
>**Default value:** `true`
>
>**automatedGuessResponses**: *Boolean* - If `true`, the codemaker can't respond to the codebreakers guesses
>
>**Default value:** `true`
>
>#### Header
>**userSession**: *String* - The user session of the user which intends to join the lobby
>#### Response
>The lobby UUID as a String.