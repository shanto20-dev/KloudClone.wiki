* /
> * Splash

* /login
> * SessionForm

* /signup
> * SessionForm

* /discover
> * SongIndex
> > * SongIndexItem

* /:username
> * ProfileInfo
> * SongIndex
> > * SongIndexItem 

* /:username/:songname
> * SongInfo
> * SongComponent
> * CommentIndex
> > * CommentIndexItem

* /upload
> * SongForm

* /:username/:songname/edit
> * SongForm
