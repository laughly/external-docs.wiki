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
```
{
    "bio": "Louis Sz\u00e9kely (born September 12, 1967),known professionally as Louis C.K., is an American comedian, actor, writer, producer, director, and editor. He is the creator, star, writer, director, executive producer, and primary editor of the acclaimed FX comedy-drama series Louie. He is known for his use of observational, self-deprecating, dark and vulgar humor in his stand-up career.",
    "birthday": "9/12/2017",
    "birthplace": "Washington, District of Columbia, USA",
    "birthyear": "1967",
    "city": "",
    "comedian_portal": false,
    "comment_count": 0,
    "country": "",
    "disabled": false,
    "facebook": "https://www.facebook.com/LouisCKSzekely/",
    "fav_count": 1393,
    "favorite": false,
    "gallery_image_objs": [
        {
            "regular": "artist-gallery-images/Artist-Gallery-KQuWjoBBVk-53LFI.png",
            "small": ""
        },
        {
            "regular": "artist-gallery-images/Artist-Gallery-KQuWjoBBVk-XYR6w.png",
            "small": "artist-gallery-images/Artist-Gallery-KQuWjoBBVk-XYR6w_small.png"
        },
        {
            "regular": "artist-gallery-images/Artist-Gallery-KQuWjoBBVk-ybeCU.png",
            "small": "artist-gallery-images/Artist-Gallery-KQuWjoBBVk-ybeCU_small.png"
        }
    ],
    "gallery_images": [
        "http://s3-us-west-2.amazonaws.com/laughly-backend-assets/artist-gallery-images/Artist-Gallery-KQuWjoBBVk-53LFI.png",
        "http://s3-us-west-2.amazonaws.com/laughly-backend-assets/artist-gallery-images/Artist-Gallery-KQuWjoBBVk-XYR6w.png",
        "http://s3-us-west-2.amazonaws.com/laughly-backend-assets/artist-gallery-images/Artist-Gallery-KQuWjoBBVk-ybeCU.png"
    ],
    "genre": "",
    "genres": [
        "F8gJpDmNol",
        "2000s-1",
        "2010s-1",
        "ls-Black-Dark",
        "ls-Insecure",
        "ar-selfDeprecating-1"
    ],
    "height": "\n6' (1.83 m)    ",
    "id": "KQuWjoBBVk",
    "instagram": "https://www.instagram.com/louisckofficial/?hl=en",
    "last_updated": "2017-04-12T16:41:23.849-07:00",
    "license_accepted": false,
    "links": [
        "http://www.louisck.net/"
    ],
    "main_genre": "",
    "name": "Louis CK",
    "official_website": "",
    "play_count": 54930,
    "playtime": 21436604,
    "profile_image_url": "artist-images/LouisCK3_sq.png",
    "profile_image_url_obj": {
        "regular": "artist-images/LouisCK3_sq.png",
        "small": ""
    },
    "quality": 3,
    "radio_only": false,
    "radio_trending_score": 32979.26253241082,
    "radios": [
        {
            "group_id": "kKgot1BubR",
            "id": "4Mutug4JQ5",
            "image_url": "",
            "name": "Drinking",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "5hAjkOHCUN",
            "image_url": "",
            "name": "Marriage Misery",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "dating",
            "image_url": "",
            "name": "Dating Woes",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "parenting",
            "image_url": "",
            "name": "Parenting Sucks",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "Louis-CK-Radio-1",
            "image_url": "",
            "name": "Louis CK Radio",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "As-Seen-on-TV-1",
            "image_url": "",
            "name": "As Seen on TV",
            "trending_score": 0
        },
        {
            "group_id": "3z4tWnvEw9",
            "id": "F8gJpDmNol",
            "image_url": "",
            "name": "Popular",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "sex2",
            "image_url": "",
            "name": "Sex",
            "trending_score": 0
        },
        {
            "group_id": "3z4tWnvEw9",
            "id": "2010s-1",
            "image_url": "",
            "name": "ar_2010s",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "Red-States-1",
            "image_url": "",
            "name": "Red States",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "Daily-Joke-1",
            "image_url": "",
            "name": "Daily Laughs",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "Top-Tracks-1",
            "image_url": "",
            "name": "Chart Topping Laughs",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "Christmas-1",
            "image_url": "",
            "name": "Happy Holidaze",
            "trending_score": 0
        },
        {
            "group_id": "kKgot1BubR",
            "id": "Sitcom-Life-1",
            "image_url": "",
            "name": "Sitcom Life",
            "trending_score": 0
        },
        {
            "group_id": "3z4tWnvEw9",
            "id": "ls-Insecure",
            "image_url": "",
            "name": "ar_Insecure",
            "trending_score": 0
        },
        {
            "group_id": "3z4tWnvEw9",
            "id": "ls-Black-Dark",
            "image_url": "",
            "name": "ar_Black/Dark",
            "trending_score": 0
        },
        {
            "group_id": "3z4tWnvEw9",
            "id": "2000s-1",
            "image_url": "",
            "name": "ar_2000s",
            "trending_score": 0
        }
    ],
    "share_count": 2,
    "slug": "Louis-CK",
    "spouse": "Alix Bailey",
    "state": "",
    "stats": {
        "explicit_tracks": 96,
        "radio_only_tracks": 85,
        "total_albums": 5,
        "total_duration": "05:17:50",
        "total_tracks": 96
    },
    "tags": [
        "Louis",
        "CK"
    ],
    "trending_score": 49667.996791198995,
    "twitter": "https://twitter.com/louiefx",
    "twitter_widget_id": "859188963411607552",
    "user_rating": {
        "average": 0,
        "local": 0,
        "num_ratings": 0,
        "rated": false
    }
}
```
### Album
```
{
    "accepted_date": "0001-01-01T00:00:00Z",
    "artist": {
        "id": "cHgdevVuqY",
        "name": "Louis Katz",
        "profile_image_url": "artist-images/AI-cHgdevVuqY-fXbFL.png"
    },
    "blocked_regions": {},
    "comedian_portal": false,
    "comment_count": 0,
    "created_at": "2016-08-10T05:29:57.818-07:00",
    "details": "",
    "disabled": false,
    "exclusive": false,
    "explicit": true,
    "fav_count": 9,
    "favorite": false,
    "first_track_info": {
        "id": "Balding-Getting-Older-Large-Women-1",
        "stream_url": ""
    },
    "id": "bkIcxdtbYo",
    "image_url": "album-images/bkIcxdtbYo-3x.jpg",
    "image_url_obj": {
        "regular": "album-images/bkIcxdtbYo-3x.jpg",
        "small": ""
    },
    "name": "If These Balls Could Talk",
    "other_artists": null,
    "play_count": 1540,
    "playtime": 240129,
    "radio_only": false,
    "record_label": "cc_records",
    "release_date": "20110307",
    "release_date_formatted": "March 2011",
    "review_status": 0,
    "share_count": 4,
    "stats": {
        "explicit_tracks": 25,
        "radio_only_tracks": 0,
        "total_duration": "49:57",
        "total_tracks": 25
    },
    "trending_score": 8374.8,
    "updated_at": "2017-04-12T16:41:41.01-07:00",
    "user_rating": {
        "average": 0,
        "local": 0,
        "num_ratings": 0,
        "rated": false
    }
}
```
### Track
### Radio
### Top-Search Result