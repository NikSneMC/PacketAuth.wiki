# How it works

## Client
- **Client is connecting to the server**
  - **Mod sends protocol version and token(if exists)**


- **Packet received**
  - **Mod puts it into it's config**

## Server
- **Player is logging in**
  - **Adding player nick to _outdated list_** 
  - **Server schedules next operations**
    - **If player still online**
      - **If player nick still in _outdated_ list**
        - **Kick player with _kick.outdated_ message**
      - **Else if _tokengen.enabled_ is "true" and there's no db and player nick not in _tokens.yml_ file**
        - **Generate random token**
        - **Send token to player**
        - **Save player's token in _tokens.yml_ file**
      - **Else if _tokengen.enabled_ is "true" and there's db and player nick not in _storage.mysql.tableName_ table**
        - **Generate random token**
        - **Send token to player**
        - **Save player's token in _storage.mysql.tableName_ table**
      - **Else if player nick not in __verified__ list**
        - **Kick player with _kick.message_ message**
      - **Else if _tokenDisabling.enabled_ is "true" and there's no db and player nick in _disabled_tokens.yml_ file**
        - **Kick player with message from _disabled_tokens.yml_ file (if specified)**
      - **Else if _tokenDisabling.enabled_ is "true" and there's db and player nick in _tokenDisabling.tableName_ table**
        - **Kick player with message from _tokenDisabling.tableName_ table (if specified)**
      - **Else pass player**
      - **Parse all placeholders**
    - **Remove player nick from _outdated_ and _verified_ lists**


- **Packet received**
  - **Parse client protocol version and player's token from packet**
  - **If protocol version is compatible**
    - **Remove player nick from _outdated_ list**
  - **If there's no db**
    - **If name in _tokens.yml_ file and token is valid**
      - **Add player nick to _verified_ list**
  - **Else**
    - **If name in _storage.mysql.tableName_ table and token is valid**
      - **Add player nick to _verified_ list** 