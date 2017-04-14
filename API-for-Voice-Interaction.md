### Sign up / Log in  
 - Use `POST /auth/signup` and `POST /auth/signin`, described here: https://laughly-api.api-docs.io/v0.6/authentication-and-user-management
 - This results in an account_id and an access_token. The token only expires if unused for ~60 days straight.
 - If you have an expired token, use `POST /auth/signin` again to obtain a new one.
 - All subsequent API requests should include the header `Authorization: account_id+access_token` (a literal '+' character between them).
 
### Search for Content  
 - ##### `GET /api/search/top/artist`  
    - Takes single param `query`
    
            {
               resultName: "Richard Pryor",
               resultType: "artist",
               resultID: "fj39jfjsfj",
               artistName: "Richard Pryor",
               artistID: "fj39jfjsfj"
               tracks: [{id: id1, album: {id: "jvnj12rven1", name: "Live on the Sunset Strip"}, artist: {id: "fj39jfjsfj", name: "Richard Pryor"}, radio_only: true, ...}, {id: id2, radio_only: false, ...}, ...],
            }
- ##### `GET /api/search/top/album`
    - Takes single param `query`
    
            {
               resultName: "Live on the Sunset Strip",
               resultType: "album",
               resultID: "21j29d92jed",
               artistName: "Richard Pryor",
               artistID: "fj39jfjsfj"
               tracks: [{id: id1, album: {id: "jvnj12rven1", name: "Live on the Sunset Strip"}, artist: {id: "fj39jfjsfj", name: "Richard Pryor"}, radio_only: true, ...}, {id: id2, radio_only: false, ...}, ...],
            }
- ##### `GET /api/search/top/radio`
    - Takes single param `query`
    
            {
               resultName: "Classic",
               resultType: "radio",
               resultID: "ifn8uhfshjd1",
            }
- ##### `GET /api/search/top/any`
    - Takes single param `query`
    - Response will look like any one of the above.
- If the search yielded no results, `resultID` will be the empty string.

### Play content
##### On-demand
- This applies to resultType `artist` and reusltType `album`.
- The search result field `tracks` may be undefined, an empty array, or populated.
  -  Even if populated, some or all of the tracks might be `radio_only`; **these tracks must be ignored**.
- If search result includes an array of tracks, play them in order (again, **skipping any with `radio_only: true`**).
- To play a track, get the streaming URL at the time of playback with:
     ###### `GET /stream/track/:track_id`
      {
        id: "jf31jd9f",
        public_url: "https://c21ijdijf2ijf.cloudfront.net/sjgij1i3fj92jd", // this is the streaming url
        info: {...} // this is a Track object
      }


- User can skip these tracks without limit. User can also navigate back to previous tracks. And he/she can seek around within any of these tracks.
- When you have reached the end of the tracks array, you can switch to radio mode, using the `artistID` as the radio id. Use the `artistName` to announce the switch to user. "That concludes the album. Now here's [artist name] radio to keep the laughs coming." (See below on how to play radio.) Once the user is in radio-mode, he/she cannot go back to previous tracks, nor can they seek within a track, and they are limited in how often they can skip a track.
- If the `tracks` array is undefined or contains only radio-only tracks, let the user know before launching him or her into the artist's radio.

##### Radio

- If the search result has `result_type: radio`, play the radio by hitting the following endpoint over and over with the radio ID. The responses to these requests will include a `stream_url` for streaming, plus some metadata about the track.
   ###### `GET /api/discovery-playlist/:radio_id/random_track`
      {
        id: "1hf8h2rd2",
        name: "Prison",
        stream_url: "https://c21ijdijf2ijf.cloudfront.net/fjij1d8wdhf912je",
        next_skip: "2011-08-30T13:22:53.108Z",
        artist: { id: "2jiejd2f", name: "Richard Pryor" },
        album: { id: "f1j9ejdjf", name: "Live on the sunset strip" },
        ...
      }
- The user is not allowed to go back to previous track or seek within a track.
- If `next_skip` is earlier than the current time, user is allowed to skip. If it's later, he/she is not allowed to skip. Make sure to check the value after each skip.
- The radio may run out of tracks, in which case the server will respond with **HTTP status code 451**
    - At this point, you could switch the user to Popular, Trending, "My Station", or "Surprise Me" (see below).

### Popular
- This is just a radio station. The ID is `F8gJpDmNol`.

### Trending
- This is just a radio station. The ID is TO BE DETERMINED.
    
### "My Station" (personalized user radio)
- This is just a radio station. The ID is `me`.

### "Surprise Me"
- This is just a radio station. The ID is `the_universe`.