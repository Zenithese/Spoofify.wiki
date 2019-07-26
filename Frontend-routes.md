## Frontend routes

### Organized Components

* Root
  * App
    * NavBar (column)
    * (main component)
    * Continuous Music Player (footer)

### What follows will render components between NavBar &  Continuous Music Player

* /
  * Splash
* /login
  * SessionForm
* /sign-up
  * SessionForm
* /browse
  * PlaylistIndex
* /playlist/playlistId
  * PlaylistComponent
  * PlaylistIndex
    * PlaylistIndexItem
* /search
  * SearchForm
* /search/results
  * ResultComponent
  * PlaylistIndex
    * PlaylistIndexItem