### Introduction
This is a detailed guide on using the Laughly API. Everything you need to know.  
It is easiest to read top-to-bottom. Response formats are detailed at the end.

### Domain name
The API server is located at [laughly.herokuapp.com](laughly.herokuapp.com).  
Questions or comments can be directed to [eric@laughradio.com](mailto:eric@laughradio.com).

### General Rules
  - Content (artists, albums, and tracks) marked with `radio_only: true` cannot be played on-demand. You can choose to not display these to the user at all, or you can display them and offer to launch the associated artist radio when the user tries to select them (see Radio section below).

### Sign up / Log in
 - Use `POST /auth/signup` and `POST /auth/signin`, described here: https://laughly-api.api-docs.io/v0.6/authentication-and-user-management
 - This will result in an account ID and an access token. The token only expires if unused for ~60 days straight.
 - If the client's token expires, use `POST /auth/signin` again to obtain a new one.
 - All subsequent API requests should include the header `Authorization: account_id+access_token` (a literal '+' character between them).

### Signed Cookies for Streaming
   - If the client can store cookies, use `GET /api/signed-cookies` every 30 minutes, or when any of your cookies have expired.
      - This returns three signed cookies, which are needed to stream without signed URLs.
   - If the client cannot store cookies, you will need to pass `stream_url=true` when you request a track for playback (see below).

### Content Metadata
   - `GET /api/artist/:artist_id` => artist object
      - Includes the artist's albums and their tracks.
   - `GET /api/album/:album_id` => album object
      - Includes the album's tracks.
   - `GET /api/track/:track_id` => track object
   - Use `GET /api/cache` to download JSON of our entire inventory (<10 megabytes) Use query param `last_updated` with the milliseconds since the UNIX epoch to get JSON of new & updated items since the client's previous query.

### Trending & New Releases
   - `GET /api/trending/artists` => array of artist stubs
   - `GET /api/trending/albums` => array of album stubs
   - `GET /api/trending/tracks` => array of track stubs
   - `GET /api/trending/radios` => array of radio stubs
      - Gets a listing of all our radios. Genre radios will be marked with `is_genre: true`.
   - `GET /api/latest/albums` => array of album stubs
   - These endpoints are paginated. Use query params `page` and `results_per_page` as needed.
   - The results will contain merely stubs. Use the endpoints in the `Content Metadata` section to get more information.

### On-Demand Streaming

      - Use query param `stream_url=true` if you can't use signed cookies and need a signed streaming URL.
      - Note: You cannot play tracks marked `radio_only: true` with this endpoint.

### Radios
   - `GET /api/radio/:radio_id/next-track` => track object
      - Gets the next track for radio `:radio_id`.
      - Use query param `stream_url=true` if you can't use signed cookies and need a signed streaming URL.
      - The user is only allowed to skip a track when `next_skip` (RFC 3339 timetsamp) is earlier than the current time.
   - Special radios:
      - Popular (id=`F8gJpDmNol`)
      - Trending (id=`trending`)
      - My Radio (id=`me`)
      - Surprise Me (id=`the_universe`)
      - Artist radios: For any artist, you can use his/her ID as a radio ID.
   - When listening to a radio, the user cannot go back, nor seek within a track. The user is only allowed to skip a track when `next_skip` property of the `/next-track` response (RFC 3339 timetsamp) is earlier than the current time.

### Search for Content
#### Multi-result Searches
   - `GET /api/search/artists` => array of artist stubs
   - `GET /api/search/albums` => array of album stubs
   - `GET /api/search/tracks` => array of track stubs
   - `GET /api/search/radios` => array of radio stubs
   - These require param `query`.
   - These are paginated. Use query params `page` and `results_per_page` as needed.
   - The results will contain merely stubs. Use the endpoints in the `Content Metadata` section to get more information.

#### Top-result Searches
   - These are useful for voice interfaces, where the user cannot visually scan multiple results.
   - `GET /api/search/top/artist` => top-search result object, with artist embedded
   - `GET /api/search/top/album` => top-search result object, with album embedded
   - `GET /api/search/top/radio` => top-search result object, with radio embedded
   - `GET /api/search/top/any` => top-search result object, with any embedded
      - The result could be an artist, an album, or a radio. Note: never a track.
   - These require param `query`.
   - Response object will have `result_id`, `result_type`, `result_name`, and `result_data`.
   - `result_data` will contain a full-fledged content object, not a stub.
   - If a search yielded no results, the `result_id` will be the empty string.

## Response Formats
### Sign-in Response
### Signed-cookies Response
### Full Cache
### Cache Update
### Artist
##### Artist Stub
### Album
##### Album Stub
### Track
##### Track Stub
### Radio
##### Radio Stub
### Top-Search Result