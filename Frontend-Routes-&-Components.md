* `/`
     * `Splash`
     
* `/login`
     * `SessionForm`
* `/signup`
     * `Sessionform`
* `photos/explore`
     * `ExplorePhotosIndex`
        * `SinglePhotoShow`
            * `CommentsShow` 
            * `CommentsForm` (if logged in)
            * `FavesOption` (if logged in)
* `photos/users/:userId`
     * `UserPhotosIndex`
    	 * `SinglePhotoShow`
	     * `CommentsShow`
	     * `CommentsForm` (if logged in)
             * `FavesOption` (if logged in)
* `photos/:userId`
     * `UserPhotosIndex`
* `photos/:userId/:photo_id`
     * `SinglePhotoShow`
	  * `CommentsShow`
	  * `CommentsForm` (if logged in)
          * `FavesOption` (if logged in)
* `/photos/:user_id/albums/`
     * `AlbumIndex` 
* `/photos/:userId/favorites`
     * `FavePhotosIndex`
    	* `SinglePhotoShow`
	   * `CommentsShow`
	   * `CommentsForm` (if logged in)
          * `FavesOption` (if logged in)               