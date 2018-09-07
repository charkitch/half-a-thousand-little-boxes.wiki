### Frontend Routes

* root 
    * app
        * NavBar
        * main
        * footer

* `/`
    * `landing`
* `/login` = login on actual site
    * `SessionForm`
* `/signup` = signup on actual site
    * `SessionForm`
* `/home-feed` = / on actual site
    * `PhotosIndex` - from followed users
        * `PhotosIndexItem`
* `/username` = /username on actual site
    * `ProfileComponent` 
    * `PhotosIndex` - from this user taken photos
       * `PhotosIndexItem`
* `/photos/new` -opens modal, ask PM about implementation
    * `PhotoNewForm`
* `/photos/:photoId` /photo/id/${title}-by-${author}
    * `PhotoShow`
* `/photos/:photoId/edit` - just for body I believe 

#bonus
* `photos/tags/` - /search/${tag}-photos


 