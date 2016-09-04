#### v2.0.0

- New entry point (QiPick) - shorter name, new API
- Chained call setup with PickRequest
- fixed possible compatibility issues (due to API requirements for some options)
- fixed gallery pick source
- Uri methods moved to UriUtils (mime type, file ext, etc)
- names of images captured by camera changed to timestamp and now have jpeg file extension
- updated sample

#### v1.3.0

- Now library only requests 'openable' content (adding corresponding Intent category)
- Extra: save `Uri` content to a `File`
- Extra: delete `Uri` content

#### v1.2.0

- Allowed MIME types of files to be picked
- Flag for local only content

#### v1.1.0

- Extra: get MIME type and file extension from `Uri`

#### v1.0.4 (First stable release)

- Changed `deleteLastCameraPic()` to use ContentResolver to delete content

#### v1.0.3

- Bugged fix for `deleteLastCameraPic()` crashes (improper `Uri` resolving)

#### v1.0.2

- Added some missing docs
- Fixed sample

#### v1.0.1

- Fixed file provider id bug (non-unique id generation), now depends on package name

#### v1.0.0

- Initial release: image pick from different sources, handling and several extras
