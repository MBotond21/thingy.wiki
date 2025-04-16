# Thingy – Manual Testing Document

## Legend
- ✅ = Pass
- ❌ = Fail
- 🚧 = Not yet tested

---

## Authentication (Register + Login)

| Test Case ID | Description                   | Expected Result                              | Actual Result | Status |
|--------------|-------------------------------|-----------------------------------------------|----------------|--------|
| AUTH-01      | Register with valid details    | User account is created, redirected to login  | User account is created as expected | ✅    |
| AUTH-02      | Register with missing fields   | Error message shown, user not registered      | Correct error message, no registered user | ✅    |
| AUTH-03      | Login with valid credentials   | Redirected to main page, user is logged in    | User correctly logged in | ✅    |
| AUTH-04      | Login with invalid credentials | Error message shown, login fails              | Correct error message shown, no user logged in | ✅    |

---

## Account Page

| Test Case ID | Description                            | Expected Result                                | Actual Result | Status |
|--------------|----------------------------------------|-------------------------------------------------|----------------|--------|
| ACC-01       | Access account page while logged out   | Redirected to login page                        | Redirected to login page | ✅    |
| ACC-02       | Access account page while logged in    | Able to access the page, content shown correctly| Able to access, content shown | ✅    |
| ACC-03       | Update profile picture                 | New picture is saved and displayed              | New picture saved, and displayed | ✅    |
| ACC-04       | Update profile description             | New description saved and visible               | New description saved, and displayed| ✅    |

---

## Main Page – Content Navigation

| Test Case ID | Description                                      | Expected Result                                | Actual Result | Status |
|--------------|--------------------------------------------------|-------------------------------------------------|----------------|--------|
| MAIN-01      | Top tracks displayed                             | Track list appears on load                      | loads correctly | ✅    |
| MAIN-01      | Top albums displayed                             | Track list appears on load                      | loads correctly | ✅    |
| MAIN-01      | Top artists displayed                            | Track list appears on load                      | loads correctly | ✅    |
| MAIN-02      | Click on a track/album/artist                    | Redirects to correct subsite                    | redirects correctly | ✅    |

---

## Playlist Manager Panel

| Test Case ID | Description                           | Expected Result                                      | Actual Result | Status |
|--------------|---------------------------------------|-----------------------------------------------------|----------------|--------|
| PL-01        | Open playlist manager after login     | Playlist panel appears                              | Panel appears | ✅    |
| PL-02        | Click on a playlist                   | Navigates to that playlist's page                   | Navigates to the correct site | ✅    |
| PL-03        | Create new playlist with + button     | Playlist is created and added to the list           | Playlist created and added to the list| ✅    |

---

## Main Player Controls

| Test Case ID | Description                 | Expected Result                                      | Actual Result | Status |
|--------------|-----------------------------|-----------------------------------------------------|----------------|--------|
| PLAYER-01    | Play/Pause toggle           | Music plays or pauses accordingly                   | Play and pause working | ✅    |
| PLAYER-02    | Skip forward/backward       | Skips to next/previous track                        | Step works | ✅    |
| PLAYER-03    | Shuffle                     | Tracks played in random order                       | Shuffles tracks in queue | ✅    |
| PLAYER-04    | Like track                  | Track added to 'Liked' playlist                     | Adds track to 'Liked' | ✅    |
| PLAYER-05    | Add to playlist             | Track added to selected playlist                    | Adds track to selected playlists | ✅    |
| PLAYER-06    | Adjust volume               | Volume changes based on slider                      | Volume changes based on the slider | ✅    |

---

## UI & Panels Behavior

| Test Case ID | Description                                 | Expected Result                                        | Actual Result | Status |
|--------------|---------------------------------------------|--------------------------------------------------------|----------------|--------|
| UI-01        | Track opened                                | Player panel appears next to main section              | Player panel appears | ✅    |
| UI-02        | Logged in user opens track                  | Playlist manager panel appears as well                 | After login the panel appears | ✅    |
| UI-03        | Drag and reorder panels                     | Panels reorder as expected and maintain functionality  | Panels reorder and maintain functionality | ✅    |

---

## Search Functionality

| Test Case ID | Description                                      | Expected Result                                        | Actual Result | Status |
|--------------|--------------------------------------------------|--------------------------------------------------------|----------------|--------|
| SEARCH-01    | Typing in search bar shows dropdown              | Suggestions appear based on input                      | Suggestions appear based on input | ✅    |
| SEARCH-02    | Click on suggestion or filter                    | Fills into search bar correctly                        | Fills the term correctly | ✅    |
| SEARCH-03    | Press Enter with valid term + filter             | Navigates to search results page with correct results  | Navigates to the search page | ✅    |

---

## Cross-Browser Testing (Optional Section)

| Test Case ID | Browser        | Key Functions Tested       | Works as Expected? | Notes       |
|--------------|----------------|----------------------------|---------------------|-------------|
| BROWSER-01   | Chrome          | Full app                   |          ✅        |             |
| BROWSER-02   | Firefox         | Full app                   | ✅ |             |
| BROWSER-04   | Edge            | Full app                   | ✅ |             |
